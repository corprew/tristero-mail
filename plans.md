# Tristero — Product & Technical Specification

**Version:** 0.1 (pre-implementation)  
**Target platform:** macOS 13 Ventura or later (designed for macOS 15 Sequoia)  
**Language:** Swift 5.9+, SwiftUI  
**Distribution target:** Developer ID (Hardened Runtime, notarized)  

---

## 1. Overview

Tristero is a macOS menu bar utility that automatically cleans up email in Apple Mail.app based on user-defined rules. Rules can expire emails based on age, read/unread status, sender address, sender domain, and subject keywords. The user configures rules by dragging emails from Mail.app directly into Tristero, which launches a wizard to configure the rule.

---

## 2. Core Concepts

### 2.1 Rule

A Rule defines a set of **conditions** and an **action** to take when those conditions are met. Rules are evaluated against messages in the **Inbox** of all Mail accounts.

**Conditions** (evaluated with configurable AND / OR logic, defaulting to OR):

| Condition type | Description |
|---|---|
| `senderEmail` | Exact match on sender email address (e.g. `deals@costco.com`) |
| `senderDomain` | Match on sender domain (e.g. `@costco.com`) |
| `subjectContains` | Subject line contains a keyword (case-insensitive) |

**Age filter** (applied after conditions match):

| Property | Description |
|---|---|
| `ageThresholdDays` | Number of days old the message must be before the rule fires |
| `applyToReadMessages` | Bool. If `false`, rule only fires on unread messages. If `true`, fires regardless of read status. |

**Action** (one of):

| Action | Description |
|---|---|
| `moveToTrash` | Moves message to Mail's Trash mailbox (recoverable for 30 days) |
| `archive` | Archives message (removes from Inbox, keeps in All Mail / Archive) |
| `applyTag(name: String)` | Applies a Mail flag/tag to the message (no deletion) |

**Other Rule properties:**

| Property | Description |
|---|---|
| `conditionLogic` | `.or` (default) or `.and` |
| `dryRun` | Bool. If `true`, rule logs matches but takes no action. |
| `isEnabled` | Bool. Rules can be individually disabled. |
| `name` | User-readable label (auto-suggested from wizard, editable) |
| `createdAt` | Date the rule was created |
| `lastRanAt` | Date of last scan that evaluated this rule |
| `lastMatchCount` | Number of messages matched on the last scan |

### 2.2 Scan

A **Scan** is one execution pass over all enabled rules against all Inbox messages. Scans happen:
- Automatically every hour while the app is running
- Manually via a "Scan Now" button in the menu bar popover

Each scan produces a **ScanResult** stored in memory (not persisted) for display in the UI. The most recent scan result is shown in the popover.

---

## 3. Architecture

```
TristeroApp (SwiftUI @main)
├── MenuBarExtra (.window style)
│   └── MenuBarPopoverView
│       ├── StatusSummaryView       (last scan time, match count)
│       ├── RuleListView            (list of rules, enable/disable toggles)
│       ├── ScanNowButton
│       └── SettingsLink / Quit
├── SettingsWindow (SwiftUI Settings scene)
│   ├── GeneralSettingsView         (notification preference, scan interval)
│   └── RulesSettingsView           (full rule management, add/edit/delete)
├── RuleWizard (Sheet / separate Window)
│   └── Multi-step wizard presented on email drop
├── RuleEngine
│   ├── MailBridge                  (AppleScript runner)
│   ├── RuleEvaluator               (applies rules to messages)
│   └── ActionExecutor              (performs trash/archive/tag actions)
├── RuleStore                       (persists rules to JSON on disk)
├── ScanScheduler                   (Timer-based, fires every hour)
└── NotificationManager             (macOS UserNotifications)
```

### 3.1 Key Design Decisions

- **No sandbox**: App is distributed via Developer ID. Sandbox is explicitly disabled. This removes the need for temporary exception entitlements and simplifies Apple Events access to Mail.
- **AppleScript via `NSAppleScript`**: Used to query and act on Mail messages. Scripts are compiled once and cached.
- **Mail.app must be running**: The app does not manage email independently of Mail. If Mail is not running when a scan fires, the scan is skipped and a warning is shown.
- **Menu bar only**: `LSUIElement = YES` in Info.plist. No Dock icon. App quits via menu bar popover button.
- **Persistence**: Rules stored as JSON at `~/Library/Application Support/Tristero/rules.json`.

---

## 4. Entitlements & Permissions

### 4.1 Required Entitlements (`.entitlements` file)

```xml
<!-- Hardened Runtime: allow sending Apple Events -->
<key>com.apple.security.automation.apple-events</key>
<true/>
```

**No app sandbox** (`com.apple.security.app-sandbox` must be absent or `false`).

### 4.2 Info.plist Keys

```xml
<!-- Human-readable explanation for macOS permission prompt -->
<key>NSAppleEventsUsageDescription</key>
<string>Tristero needs to access Mail to read and manage your email messages according to your rules.</string>

<!-- Hide from Dock and App Switcher -->
<key>LSUIElement</key>
<true/>
```

### 4.3 First-Launch Permission Flow

On first run, when the app first attempts to send an Apple Event to Mail, macOS will show a system permission dialog: *"Tristero wants access to control Mail."* The app should:

1. Detect that Mail permission has not been granted (catch `OSStatus` error `-1743`)
2. Show an onboarding sheet explaining why the permission is needed
3. Trigger a benign Apple Event to Mail (e.g. check if it's running) to prompt the dialog
4. After permission is granted, proceed normally

---

## 5. MailBridge (AppleScript Layer)

`MailBridge` is a Swift actor responsible for all communication with Mail.app.

### 5.1 Core Scripts

All scripts return JSON strings for easy parsing back in Swift.

**Fetch Inbox messages:**
```applescript
tell application "Mail"
    set result to ""
    set msgList to {}
    repeat with acct in accounts
        set inboxMessages to messages of mailbox "INBOX" of acct
        repeat with msg in inboxMessages
            set msgData to {id:(id of msg) as string, ¬
                sender:(sender of msg), ¬
                subject:(subject of msg), ¬
                dateReceived:(date received of msg) as string, ¬
                isRead:(read status of msg)}
            set end of msgList to msgData
        end repeat
    end repeat
    -- (serialize msgList to JSON via a helper)
end tell
```

**Move message to Trash (by message id):**
```applescript
tell application "Mail"
    set theMsg to first message of inbox whose id is MSG_ID
    move theMsg to trash
end tell
```

**Archive message:**
```applescript
tell application "Mail"
    set theMsg to first message of inbox whose id is MSG_ID
    move theMsg to mailbox "[Gmail]/All Mail" of account ACCOUNT_NAME
    -- fallback: move to mailbox "Archive" if All Mail not found
end tell
```

**Apply flag/tag:**
```applescript
tell application "Mail"
    set theMsg to first message of inbox whose id is MSG_ID
    set flagged status of theMsg to true
    -- Mail.app supports colored flags (flag index 0-6); use index 0 (orange) by default
    set flag index of theMsg to 0
end tell
```

### 5.2 MailBridge Swift Interface

```swift
actor MailBridge {
    func fetchInboxMessages() async throws -> [MailMessage]
    func moveToTrash(messageId: String, accountName: String) async throws
    func archive(messageId: String, accountName: String) async throws  
    func applyTag(messageId: String, accountName: String, flagIndex: Int) async throws
    func isMailRunning() async -> Bool
}
```

### 5.3 Error Handling

- If Mail is not running: throw `MailBridgeError.mailNotRunning`. Scan is skipped.
- If permission denied (OSStatus -1743): throw `MailBridgeError.permissionDenied`. Trigger onboarding flow.
- If a message cannot be found (may have been moved/deleted already): log and skip, do not throw.

---

## 6. RuleEngine

### 6.1 RuleEvaluator

Takes a `[MailMessage]` and a `[Rule]` and returns a `[RuleMatch]`.

```swift
struct MailMessage {
    let id: String
    let accountName: String
    let senderAddress: String      // full "Name <email@domain.com>" or "email@domain.com"
    let senderEmail: String        // extracted email only
    let senderDomain: String       // extracted domain only (e.g. "costco.com")
    let subject: String
    let dateReceived: Date
    let isRead: Bool
}

struct RuleMatch {
    let rule: Rule
    let message: MailMessage
}
```

**Evaluation logic per message per rule:**

1. Check `rule.isEnabled`. If false, skip.
2. Evaluate conditions based on `rule.conditionLogic`:
   - For `.or`: any condition matches → proceed
   - For `.and`: all conditions must match → proceed
3. Check age: `Date() - message.dateReceived >= rule.ageThresholdDays * 86400`
4. Check read filter: if `rule.applyToReadMessages == false` and `message.isRead == true` → skip
5. If all checks pass → add to matches

### 6.2 ActionExecutor

Takes `[RuleMatch]` and executes actions via `MailBridge`.

- If `rule.dryRun == true`: log the match, do not call MailBridge
- Otherwise: call the appropriate MailBridge method
- Collect results into a `ScanResult`

```swift
struct ScanResult {
    let timestamp: Date
    let matchCount: Int
    let dryRunMatchCount: Int
    let actionsPerformed: [ActionRecord]
    let errors: [String]
}

struct ActionRecord {
    let ruleName: String
    let messageSubject: String
    let senderEmail: String
    let action: RuleAction
    let wasDryRun: Bool
}
```

---

## 7. ScanScheduler

```swift
class ScanScheduler: ObservableObject {
    @Published var lastScanResult: ScanResult?
    @Published var isScanning: Bool = false
    
    private var timer: Timer?
    let intervalSeconds: TimeInterval = 3600 // 1 hour
    
    func start()   // start hourly timer
    func stop()    // stop timer (on app quit)
    func runNow()  // manual trigger
}
```

The scheduler calls `RuleEngine.scan()` on each tick. If a scan is already running, the new tick is skipped.

---

## 8. RuleStore

Persists rules to `~/Library/Application Support/Tristero/rules.json`.

```swift
class RuleStore: ObservableObject {
    @Published var rules: [Rule] = []
    
    func load()
    func save()
    func add(_ rule: Rule)
    func update(_ rule: Rule)
    func delete(_ rule: Rule)
    func reorder(from: IndexSet, to: Int)
}
```

Rules are `Codable`. The JSON file is written atomically.

---

## 9. UI Specification

### 9.1 Menu Bar Popover

Style: `.menuBarExtraStyle(.window)`. Fixed width ~320pt, variable height.

**Sections (top to bottom):**

1. **App header**: "Tristero" title + small envelope-with-clock icon
2. **Status row**: "Last scan: 2 min ago · 3 messages acted on" (or "No scans yet")
3. **Rule list**: compact list of rules showing name, on/off toggle, last match count badge
4. **Scan Now button**: triggers immediate scan, shows spinner while running
5. **Divider**
6. **Settings...** link → opens Settings window
7. **Quit Tristero** button

### 9.2 Settings Window

Standard macOS `Settings` scene with two tabs:

**General tab:**
- Notifications: Off / On (toggle). When on, show macOS notification after each scan if any actions were taken.
- Notification detail level: "Summary only" (e.g. "3 messages acted on") vs "Per-message" (lists subjects)
- Scan interval: currently fixed at 1 hour (display only, not editable in v1)
- "Open at Login" toggle (uses `SMAppService.mainApp`)

**Rules tab:**
- Full list of rules with: name, conditions summary, action, age threshold, enabled toggle
- Add button (opens RuleWizard in "manual" mode, no pre-filled email)
- Edit button per rule (opens RuleWizard pre-filled)
- Delete button per rule (confirmation alert)
- Drag to reorder (rules evaluated in order; first match wins per message)

### 9.3 Drop Target

The menu bar popover includes a **drop zone** — a visually distinct area at the bottom of the popover (or the entire popover background) that accepts email drops from Mail.app.

**Drop zone behavior:**
- Shows dashed border + "Drop an email to create a rule" hint text when popover is open
- On hover during drag (from Mail): highlight with accent color border
- On successful drop: immediately open RuleWizard sheet with pre-filled data from the dropped message

**Accepted pasteboard types (in priority order):**
1. `public.url` with `message://` scheme — contains message ID
2. `com.apple.mail.PasteboardTypeMessageTransfer` — Mail's proprietary type

After receiving the drop, use AppleScript to look up the full message details by message URL / ID.

**Fallback if Mail lookup fails:** open wizard with only the data extractable from the pasteboard (may be limited to message ID or subject).

### 9.4 RuleWizard

A multi-step sheet (presented modally over the Settings window or as a floating window if triggered from popover drop).

**Step 1 — Match Conditions**

- Pre-filled from dropped email (if applicable):
  - Sender email address (pre-checked)
  - Sender domain (pre-checked)
  - Subject keywords (extracted from subject, not pre-checked by default)
- User can check/uncheck each condition, edit values
- Condition logic selector: OR / AND (defaults to OR)
- Preview: shows sender name/address and subject of the dropped email for reference

**Step 2 — Age & Read Filter**

- "Act on messages older than: [__] days" (stepper + text field, default 7)
- "Apply to:" segmented control:
  - "Unread messages only" (default)
  - "All messages (read and unread)"

**Step 3 — Action**

- Action picker (radio buttons):
  - Move to Trash *(default)*
  - Archive
  - Apply tag → shows tag color picker (Mail flag colors: orange, red, yellow, blue, purple, green, grey)
- Dry run toggle: "Preview only (don't take action)" — if on, rule will log matches but not act

**Step 4 — Review & Name**

- Auto-generated name (e.g. "Trash Costco after 7 days unread")
- Editable name field
- Summary of the rule in plain English
- "Save Rule" button → saves and closes wizard

**Navigation:** Back/Next buttons. Cancel at any step discards.

---

## 10. Notifications

Uses `UNUserNotificationCenter`. Notification permission is requested on first enable in Settings.

**Notification format (summary mode):**
- Title: "Tristero"
- Body: "3 messages moved to trash, 1 archived."

**Notification format (per-message mode):**
- Title: "Tristero — 4 messages acted on"
- Body: Lists up to 5 subjects, truncated if more

Notifications are only sent if at least one non-dry-run action was performed in the scan.

---

## 11. Data Model (Codable)

```swift
struct Rule: Identifiable, Codable {
    let id: UUID
    var name: String
    var isEnabled: Bool
    var conditions: [RuleCondition]
    var conditionLogic: ConditionLogic    // .and | .or
    var ageThresholdDays: Int
    var applyToReadMessages: Bool
    var action: RuleAction
    var dryRun: Bool
    var createdAt: Date
    var lastRanAt: Date?
    var lastMatchCount: Int
}

enum RuleCondition: Codable {
    case senderEmail(String)
    case senderDomain(String)
    case subjectContains(String)
}

enum ConditionLogic: String, Codable {
    case and, or
}

enum RuleAction: Codable {
    case moveToTrash
    case archive
    case applyTag(flagIndex: Int)   // 0=orange, 1=red, 2=yellow, 3=blue, 4=purple, 5=green, 6=grey
}
```

---

## 12. File Structure

```
Tristero/
├── TristeroApp.swift               (@main, MenuBarExtra, Settings scene)
├── Info.plist                      (LSUIElement=YES, NSAppleEventsUsageDescription)
├── Tristero.entitlements           (apple-events entitlement, NO sandbox)
│
├── Model/
│   ├── Rule.swift                  (Rule, RuleCondition, RuleAction, ConditionLogic)
│   ├── MailMessage.swift           (MailMessage struct)
│   └── ScanResult.swift            (ScanResult, ActionRecord)
│
├── Engine/
│   ├── MailBridge.swift            (actor, NSAppleScript wrappers)
│   ├── RuleEvaluator.swift         (pure logic, no side effects)
│   ├── ActionExecutor.swift        (calls MailBridge, collects ScanResult)
│   ├── RuleEngine.swift            (orchestrates evaluator + executor)
│   └── ScanScheduler.swift         (Timer-based scheduler, @ObservableObject)
│
├── Store/
│   └── RuleStore.swift             (JSON persistence, @ObservableObject)
│
├── Notifications/
│   └── NotificationManager.swift   (UNUserNotificationCenter wrapper)
│
└── UI/
    ├── MenuBarPopoverView.swift     (main popover content)
    ├── DropZoneView.swift          (drag-drop target, NSViewRepresentable or .onDrop)
    ├── Settings/
    │   ├── SettingsView.swift       (TabView container)
    │   ├── GeneralSettingsView.swift
    │   └── RulesSettingsView.swift
    └── Wizard/
        ├── RuleWizardView.swift     (step container + navigation)
        ├── WizardStep1Conditions.swift
        ├── WizardStep2AgeFilter.swift
        ├── WizardStep3Action.swift
        └── WizardStep4Review.swift
```

---

## 13. Drag & Drop Implementation Notes

The drop target needs to handle Mail.app's pasteboard types. This is best implemented as an `NSViewRepresentable` wrapping a custom `NSView` that registers for dragging.

**Key implementation points:**

1. Register for types in `awakeFromNib` / setup:
   ```swift
   view.registerForDraggedTypes([
       NSPasteboard.PasteboardType("public.url"),
       NSPasteboard.PasteboardType("com.apple.mail.PasteboardTypeMessageTransfer")
   ])
   ```

2. In `draggingEntered`: return `.copy` if pasteboard contains a `message://` URL

3. In `performDragOperation`: 
   - Extract `public.url` string from pasteboard
   - Check if it starts with `message://`
   - Pass the message URL string to `MailBridge` to look up details via AppleScript
   - Post a notification / call a callback to trigger the wizard

4. AppleScript to look up message by URL:
   ```applescript
   tell application "Mail"
       set theURL to "message:<MESSAGE_ID>"
       -- Mail can open a message URL; use it to find the message
       set msgs to (every message whose message id is "MESSAGE_ID")
       if (count of msgs) > 0 then
           set msg to item 1 of msgs
           -- extract properties...
       end if
   end tell
   ```
   Note: The `message://` URL format is `message:%3CMESSAGE_ID%3E` (URL-encoded `<MESSAGE_ID>`). Decode the URL to extract the message ID before querying.

5. **Popover must be open for the drop zone to be visible.** Consider whether to also register the menu bar icon itself as a drop target using `NSStatusItem` + drag pasteboard monitoring, as an alternative UX.

---

## 14. AppleScript Execution in Swift

Use `NSAppleScript` for synchronous script execution. Cache compiled scripts.

```swift
actor MailBridge {
    private var compiledScripts: [String: NSAppleScript] = [:]
    
    private func run(scriptSource: String) throws -> NSAppleEventDescriptor {
        let script: NSAppleScript
        if let cached = compiledScripts[scriptSource] {
            script = cached
        } else {
            guard let s = NSAppleScript(source: scriptSource) else {
                throw MailBridgeError.compilationFailed
            }
            var compileError: NSDictionary?
            s.compileAndReturnError(&compileError)
            if let error = compileError {
                throw MailBridgeError.compilationError(error.description)
            }
            compiledScripts[scriptSource] = s
            script = s
        }
        var executeError: NSDictionary?
        let result = script.executeAndReturnError(&executeError)
        if let error = executeError {
            let code = (error[NSAppleScript.errorNumber] as? Int) ?? 0
            if code == -1743 { throw MailBridgeError.permissionDenied }
            throw MailBridgeError.executionError(error.description)
        }
        return result
    }
}
```

**Important:** `NSAppleScript.executeAndReturnError` is synchronous and must not be called on the main thread. Since `MailBridge` is an `actor`, its methods run on the actor's executor (a background thread). Do not `await` MailBridge methods from the main thread without using `Task { }`.

---

## 15. Open Questions / Future Work

- **Archive mailbox name**: Gmail uses `[Gmail]/All Mail`; iCloud uses `Archive`; other providers vary. The ActionExecutor should attempt to find the correct archive mailbox by trying known names in order, and fall back to prompting the user to select the mailbox on first archive action.
- **Performance**: Fetching all Inbox messages via AppleScript on large inboxes may be slow. Consider adding a "fetch only messages received in last N days" filter to the AppleScript query to reduce the working set.
- **Multiple conditions of the same type**: e.g. two `subjectContains` conditions — should both be allowed? v1 assumes yes (OR logic: match either keyword).
- **Rule ordering / priority**: First matching rule per message wins. Future: option to continue evaluating remaining rules after a match.
- **App Store path**: If App Store distribution is desired in the future, the MailBridge layer should be abstracted behind a protocol so it can be swapped for a direct IMAP implementation (e.g. using MailCore2 or a native Swift IMAP library) without changing the rest of the app.
- **Tag support**: Mail.app only supports 7 flag colors, not arbitrary named tags/labels. Gmail labels are not accessible via AppleScript. This is a known limitation of the AppleScript approach.
- **Undo**: Consider a "recent actions" log with an undo button in the popover (using Mail's `move` AppleScript to reverse trash/archive within a short window).
