# Alerts and Toasts

DesignFoundation has two feedback mechanisms for talking to the user without navigating anywhere:

- **Alerts** (`.dfAlert`): blocking. The user must respond before continuing.
- **Toasts** (`DFToastQueue` plus `.dfToast()`): non-blocking, queued, auto-dismissing. Toasts are drawn by the popup engine described in [[Popups]].

For modals, sheets, popovers, tooltips, the command palette and the image gallery, see [[Overlays-and-Feedback]]. There is no `DFAlert` or `DFToast` view type to construct: alerts are a view modifier, and toasts are a queue object you call `show` on.

**Related pages:** [[Popups]] · [[Advanced-Popups]] · [[Theming]] · [[Buttons]]

## Decision guide

| Situation | Use | Why |
|---|---|---|
| Destructive action that cannot be undone | `.dfAlert` | Requires explicit confirmation |
| Error the user must acknowledge | `.dfAlert` | Blocks until resolved |
| Action succeeded in the background | `DFToastQueue` | Non-blocking, auto-dismisses |
| Non-critical sync or network failure | `DFToastQueue` with `.error` | Informational |
| Failure requiring a decision (retry or cancel) | `.dfAlert` | Forces a choice |
| Low-stakes confirmation with an Undo | `DFToastQueue` with `actionTitle:` and `action:` | Reversible without a dialog |

---

## Alerts

`.dfAlert` is a themed wrapper over SwiftUI's native `.alert`, so the presentation, focus handling and button layout are the system's. There are two overloads.

```text
// 1. Configuration form
func dfAlert(isPresented: Binding<Bool>, configuration: DFAlertConfiguration) -> some View

// 2. Inline form (builds a DFAlertConfiguration for you)
func dfAlert(
    isPresented: Binding<Bool>,
    title: String,
    message: String? = nil,
    actions: [DFAlertAction] = [DFAlertAction(title: "OK")]
) -> some View
```

Note the label is `configuration:`, not `alert:`, and there is no `DFAlert` type.

### Data types

| Type | Shape |
|---|---|
| `DFAlertConfiguration` | `init(title: String, message: String? = nil, actions: [DFAlertAction] = [DFAlertAction(title: "OK")])` |
| `DFAlertAction` | `init(title: String, role: DFAlertActionRole? = nil, action: (@MainActor @Sendable () -> Void)? = nil)` |
| `DFAlertActionRole` | `.destructive`, `.cancel` (no others) |

Roles map to SwiftUI's `ButtonRole`. Every button dismisses the alert (native behavior) and then runs its `action`, if any. Alerts have no item-binding overload: keep the pending item in your own state and read it in the configuration.

```swift
struct DeleteConfirmation: View {
    @State private var showAlert = false

    var body: some View {
        DFButton("Delete project", style: .outlined, role: .destructive) { showAlert = true }
            .dfAlert(isPresented: $showAlert, configuration: DFAlertConfiguration(
                title: "Delete project?",
                message: "This cannot be undone.",
                actions: [
                    DFAlertAction(title: "Cancel", role: .cancel),
                    DFAlertAction(title: "Delete", role: .destructive) { deleteProject() },
                ]
            ))
    }

    func deleteProject() { }
}
```

Inline form with the default single "OK" action:

```swift
struct InfoAlert: View {
    @State private var show = false

    var body: some View {
        DFButton("Show") { show = true }
            .dfAlert(isPresented: $show, title: "Saved", message: "Your changes were stored.")
    }
}
```

### Alert then toast

Native alerts dismiss themselves, so a follow-up toast can be queued from the action closure:

```swift
struct AlertThenToast: View {
    @State private var showSignOut = false

    var body: some View {
        DFButton("Sign out") { showSignOut = true }
            .dfAlert(isPresented: $showSignOut, title: "Sign out?", actions: [
                DFAlertAction(title: "Cancel", role: .cancel),
                DFAlertAction(title: "Sign out", role: .destructive) {
                    DFToastQueue.shared.show(text: "Signed out", icon: "checkmark.circle", severity: .success)
                },
            ])
    }
}
```

---

## Toasts

`DFToastQueue` is a `@MainActor` `ObservableObject` with a shared instance (`DFToastQueue.shared`) and a published `messages: [DFToastMessage]` array. You can also create your own queue and pass it to `.dfToast(queue:)`.

### Root setup

Apply `.dfToast()` once at the scene root, and put `.dfThemePreset(_:)`, `.dfTheme(_:)` and `.dfToastStyle(_:)` after it: toasts read the environment from outside the `.dfToast()` modifier.

```swift
@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup {
            Text("Hello")
                .dfToast()
                .dfThemePreset(.slate)
        }
    }
}
```

`dfToast(queue:)` defaults to `.shared`. `dfToast(queue:style:)` also takes a style, see below.

### Showing a toast

```text
func show(_ message: DFToastMessage)

func show(
    text: String,
    icon: String? = nil,
    duration: TimeInterval = 3.0,
    severity: DFToastSeverity = .info,
    position: DFPopupPosition = .top,
    title: String? = nil,
    actionTitle: String? = nil,
    action: (@MainActor @Sendable () -> Void)? = nil
)

func dismiss(id: UUID)
```

Only `text` is required. `icon` is an SF Symbol name; when it is `nil`, no icon badge is drawn. `duration` is the time on screen. `position` is any of the nine `DFPopupPosition` values. A `title` renders as a bold headline above the text. The action button shows only when both `actionTitle` and `action` are given; tapping runs the action and dismisses the toast. `DFToastMessage` (`Identifiable`, `Sendable`) has the same initializer parameters and a computed `hasAction`.

`DFToastSeverity` cases: `.info`, `.success`, `.warning`, `.error`. The colors come from the theme (`info`, `success`, `warning` and `destructive` color tokens). VoiceOver prefixes non-info severities with "Success", "Warning" or "Error".

```swift
struct ToastExamples: View {
    var body: some View {
        VStack {
            DFButton("Saved") {
                DFToastQueue.shared.show(text: "Saved successfully", icon: "checkmark.circle.fill", severity: .success)
            }
            DFButton("Failed", style: .outlined) {
                DFToastQueue.shared.show(text: "Upload failed", icon: "exclamationmark.triangle.fill", severity: .error, position: .bottom)
            }
            DFButton("Undo", style: .ghost) {
                DFToastQueue.shared.show(
                    text: "Moved to the trash", icon: "trash", severity: .info,
                    title: "Deleted", actionTitle: "Undo", action: { restoreItem() }
                )
            }
        }
        .dfToast()
    }

    func restoreItem() { }
}
```

`DFToastQueue` is `@MainActor`. From a background context, hop over first:

```swift
func syncInBackground() async {
    // ... work off the main actor ...
    await MainActor.run {
        DFToastQueue.shared.show(text: "Sync complete", severity: .success)
    }
}
```

### Queue behavior

- Messages are shown one at a time, first in first out: the head of `messages` is the visible toast.
- Each toast auto-dismisses after its own `duration`; tapping it dismisses it early, and it can be swiped toward its edge.
- Toasts are announced to VoiceOver when they appear (title and text), without moving focus.
- Hosted by the popup engine: floating styles are drawn as a floater (`DFPopupConfiguration.floater`), flush styles as a `.toast` popup, both without a backdrop so touches reach the content underneath.

### Toast styles

Eight styles conform to `DFToastStyle`. Each has a static shorthand.

| Style | Shorthand | Layout | Look |
|---|---|---|---|
| `DFDefaultToastStyle` | `.default` | floating | Themed capsule, elevated surface, hairline border, layered shadow, severity icon badge |
| `DFTintedToastStyle` | `.tinted` | floating | Elevated surface washed with the severity color |
| `DFFilledToastStyle` | `.filled` | floating | Solid severity capsule, contrast-adapted foreground |
| `DFInverseToastStyle` | `.inverse` | floating | `textPrimary` background with `background` text |
| `DFFrostedToastStyle` | `.frosted` | floating | Material blur capsule with a light rim |
| `DFGlassToastStyle` | `.glass` (iOS/macOS 26+) | floating | Liquid Glass tinted by severity; frosted when `theme.materials.preferLiquidGlass` is false |
| `DFBannerToastStyle` | `.banner` | flush | Full-width bar at the screen edge with a severity stripe |
| `DFCompactToastStyle` | `.compact` | floating | Small single-line pill |

`DFToastLayout` is `.floating` (the protocol default) or `.flush`; it picks the popup kind that hosts the style. To write your own style, conform to `DFToastStyle` and implement `makeBody(configuration:)`, which receives a `DFToastStyleConfiguration` (`message`, `theme`, `dismiss`, and `performAction()` to run the message action then dismiss).

Style the toast layer with `.dfToast(style:)`. Toasts are drawn in an overlay owned by `.dfToast()`, so they read the environment from outside that modifier:

```swift
struct ToastStyling: View {
    var body: some View {
        VStack {
            Text("A").dfToast(style: .tinted)                // works
            Text("B").dfToast().dfToastStyle(.compact)       // works
            // Text("C").dfToastStyle(.tinted).dfToast()     // does NOT restyle toasts
        }
    }
}
```

`.dfToastStyle(_:)` sets `EnvironmentValues.dfToastStyle`; `.dfToast(style:)` is preferred when you style the toast layer itself.

### Toast tokens

There is no toast token struct. Toast surfaces use the theme's colors, spacing, typography (`labelLarge`, `label`, `bodySmall`) and shadows directly, and the popup engine's `DFPopupTokens` (`theme.components.popup`) affects the floater inset and the animation spring. See [[Popups]].

---

## Accessibility

- Alerts are native SwiftUI alerts: VoiceOver, focus and Escape handling are the system's.
- Toasts announce their title and text via `AccessibilityNotification.Announcement` when they become the visible toast, and expose a spoken label with the severity prefix.
- A toast title is marked as a header; the action button is labeled with its `actionTitle`.
- At accessibility Dynamic Type sizes the icon, text and action stack vertically and the text is no longer line-limited.

## Pro

DesignFoundation Pro adds finished toast presets built on the same engine: an undo toast with a live countdown, a progress toast that morphs to success or failure, and stacked notification banners. See [[Advanced-Popups]].

---

*See also: [[Overlays-and-Feedback]] · [[Popups]] · [[Theming]] · [[Buttons]]*
