# Popups and Toasts

`.dfPopup` is the single presentation engine behind DesignFoundation's toasts, floaters, and centered cards. It is a view modifier, not a constructible view: you attach it to the content the popup should appear over and drive it with a binding. `DFToastQueue` and `.dfToast()` run on the same engine.

Popups are themed automatically — corner radius, padding, max width, and backdrop opacity come from the active `DFTheme`.

## Quick Start

```swift
struct ContentView: View {
    @State private var showCard = false
    @State private var showBanner = false

    var body: some View {
        VStack {
            DFButton("Show card") { showCard = true }
            DFButton("Show banner") { showBanner = true }
        }
        // Centered card with a dimmed backdrop (default configuration)
        .dfPopup(isPresented: $showCard) {
            Text("Hello from a popup")
        }
        // Full-width banner flush with the bottom edge
        .dfPopup(isPresented: $showBanner, configuration: .toast(position: .bottom)) {
            Text("Saved")
        }
    }
}
```

## Presenting

Two modifiers are available.

```swift
// Boolean-driven
.dfPopup(isPresented: $show, configuration: .centered, onDismiss: { }) { Content() }

// Item-driven — the item must be Identifiable. Changing the item's id while
// presented restarts auto-dismiss.
.dfPopup(item: $selected) { item in Text(item.title) }
```

## Kinds

`DFPopupKind` controls the shape of the popup surface.

| Kind | Shape | Preset |
|---|---|---|
| `.center` | Width-limited card, inset from the edges, dimmed backdrop | `DFPopupConfiguration.centered` |
| `.toast` | Full-width and flush with the edge, extending under the safe area, no backdrop | `.toast(position:autoDismissAfter:dismissOnDrag:)` |
| `.floater` | Inset from the edges by the popup padding token, rounded corners, no backdrop | `.floater(position:autoDismissAfter:dismissOnDrag:)` |

Toast and floater presets let touches pass through to the host view.

## Positions

`DFPopupPosition` has nine values: `.topLeading`, `.top`, `.topTrailing`, `.leading`, `.center`, `.trailing`, `.bottomLeading`, `.bottom`, `.bottomTrailing`. Each position has an `exitEdge` — the screen edge the popup enters from and leaves toward (`.center` uses the bottom).

```swift
.dfPopup(isPresented: $show, configuration: .floater(position: .bottomTrailing)) {
    Text("Inset, drag to dismiss")
}
```

## DFPopupConfiguration

`DFPopupConfiguration` is a plain, `Sendable`, `Equatable` value — safe to store and share.

| Property | Default | Meaning |
|---|---|---|
| `kind` | `.center` | Surface shape (see above) |
| `position` | `.center` | Where the popup rests |
| `transition` | `.automatic` | `.automatic` (scale for center, slide otherwise), `.slide`, `.scale`, `.fade`, `.none`, `.asymmetric(insert:remove:)` |
| `animation` | `nil` | Overrides the theme animation; `nil` uses the theme |
| `autoDismissAfter` | `nil` | Seconds until the popup dismisses itself |
| `dismissOnTap` | `false` | Tap the popup to dismiss |
| `dismissOnOutsideTap` | `true` | Tap outside to dismiss |
| `dismissOnDrag` | `false` | Drag toward the exit edge to dismiss (never dismisses when dragging away from it) |
| `dimsBackground` | `true` | Dim the host and block touches to it |

## Toasts With Positions

`DFToastQueue` gained a `position:` parameter (default `.top`). Existing call sites are source-compatible.

```swift
DFToastQueue.shared.show(text: "Saved", severity: .success, position: .bottom)
DFToastQueue.shared.show(text: "Upload failed", severity: .error)   // top, as before
```

Toasts now also support tap-to-dismiss and swipe-to-dismiss toward their edge. See [[Alerts-and-Toasts]] for queue behavior and severities.

## Styling

Restyle every popup in a subtree with `DFPopupStyle` (same `makeBody(configuration:)` pattern as the other style protocols). The built-in style is `.standard`.

```swift
ContentView().dfPopupStyle(.standard)
```

Tune a single theme's popups without touching the rest of the theme via `DFPopupTokens`:

```swift
var theme = DFTheme.slateLight
theme.components.popup = DFPopupTokens(cornerRadius: 20, maxWidth: 360, backdropOpacity: 0.5)
```

All fields are optional; `nil` inherits (`cornerRadius` from `radius.lg`, `padding` from `spacing.lg`, `maxWidth` 420, `backdropOpacity` 0.35).

## DFPopupHost

`.dfPopup` is built on the public `DFPopupHost`. Use it directly only when you need to embed a popup layer inside a custom container.

```swift
DFPopupHost(isPresented: $show, configuration: .toast()) { Text("Hello") }
```

## Advanced Popups

Scrollable popups, window-level presentation above sheets, a priority queue, motion presets, and haptics are available in DesignFoundation Pro. See [[Advanced-Popups]].

## Availability

Requires DesignFoundation 1.6.0 or later. No platform guards are needed on any iOS 18, macOS 15, or visionOS 2 target.
