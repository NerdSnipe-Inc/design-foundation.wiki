# Advanced Popups (Pro)

DesignFoundation Pro builds on the free [[Popups]] engine (`DFPopupConfiguration`, `DFPopupHost`) with a scrollable popup, window-level presentation, a priority-based coordinator, motion presets, and haptics. These are modifiers and a coordinator object, not constructible views.

Requires DesignFoundationPro 2.2.0 or later, which depends on DesignFoundation 1.6.0 or later.

## DFScrollPopup

A scrollable popup with a pinned header. Dragging dismisses **only** when the scroll content is at its top; otherwise the drag scrolls, so the two gestures never fight.

```swift
YourContentView().dfScrollPopup(isPresented: $showScrollPopup, maxHeightFraction: 0.6) {
    Text("Release notes")          // pinned header
} content: {
    Text("Long, scrollable content…")
}
```

Pass `fromTop: true` to present from the top edge.

## Window presentation

`dfPopupWindow` presents a popup in its own window so it appears above sheets, full-screen covers, and navigation bars. Toasts and floaters pass touches through everywhere except on the popup itself.

```swift
YourContentView().dfPopupWindow(isPresented: $showPopup, configuration: .toast(position: .top)) {
    Text("Above the sheet")
}
```

iOS only — macOS and visionOS fall back to a regular overlay.

## DFPopupCenter

One presenter for many popups. Only one shows at a time; the rest wait, ordered by `DFPopupPriority` (`.low`, `.normal`, `.high`, `.critical`). A higher priority preempts the current popup. Presenting an id that is already showing or waiting **replaces** it instead of stacking a duplicate.

```swift
@StateObject private var popups = DFPopupCenter()

YourContentView().dfPopupCenter(popups)

popups.present(id: "offline", priority: .high, configuration: .toast(), haptic: .warning) {
    VStack {
        Text("You're offline")
        DFPopupCountdownBar(duration: 3)   // match the configuration's autoDismissAfter
    }
}
popups.dismiss(id: "offline")
```

## Motion

`DFPopupMotion` provides spring presets — `.snappy`, `.bouncy`, `.gentle`, `.custom` — and lets a popup enter and exit through different edges.

```swift
let bouncy = DFPopupConfiguration.floater(position: .bottom)
    .motion(.bouncy, enterFrom: .bottom, exitTo: .trailing)
```

## Haptics

`DFPopupHaptic` offers `.light`, `.medium`, `.selection`, `.success`, `.warning`, and `.error`. It is a no-op on visionOS.

```swift
DFPopupHaptic.success.play()
```

## DFPopupCountdownBar

A thin progress bar that counts down a popup's remaining time. Set its `duration` to the configuration's `autoDismissAfter`.
