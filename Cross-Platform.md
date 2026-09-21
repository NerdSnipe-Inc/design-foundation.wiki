# Cross-Platform

DesignFoundation targets iOS 18+, macOS 15+ and visionOS 2+ (`Package.swift` declares `.iOS(.v18)`, `.macOS(.v15)`, `.visionOS(.v2)`). Almost every component is written once in plain SwiftUI and has no platform code at all. This page lists the places where the source does branch, so you know exactly where the seams are and when you need a platform guard in your own code.

**Related pages:** [[Getting-Started]] · [[Theming]] · [[Navigation]] · [[Overlays-and-Feedback]] · [[Liquid-Glass]]

---

## DFPlatformContext

`.dfTheme(_:)` (and `.dfThemePreset(_:)`, which calls it) injects two environment values: `\.dfTheme` and `\.dfPlatformContext` (`Core/Modifiers/View+DFTheme.swift`). `DFPlatformContext` is a public `Sendable` struct with three stored properties:

| Property | Type | Value |
|---|---|---|
| `idiom` | `UIUserInterfaceIdiom` (or `Int` when UIKit is unavailable) | On iOS and visionOS, `UIDevice.current.userInterfaceIdiom`. On macOS, `.mac` (or `5` without UIKit). |
| `horizontalSizeClass` | `UserInterfaceSizeClass` | The environment's `horizontalSizeClass` at the point `.dfTheme` is applied, or `.regular` when the environment has none. |
| `isLiquidGlassAvailable` | `Bool` | `true` when `#available(iOS 26, macOS 26, *)` holds. |

Because the check is written `#available(iOS 26, macOS 26, *)`, it is also `true` on visionOS, where the wildcard matches.

There is also `DFPlatformContext.current` (`@MainActor`), which resolves the same facts for the current process. Its `horizontalSizeClass` is hard-coded to `.regular` because a static property cannot read the environment; inside a view hierarchy read the environment value instead. Before `.dfTheme` is applied, `\.dfPlatformContext` holds a sentinel default (phone idiom on iOS/visionOS, `.regular`).

**No built-in component reads `dfPlatformContext` in 1.7.1.** A search of `Sources/DesignFoundation` finds it only in the two files that define and inject it. It is exposed so your own views can branch on the same facts:

```swift
struct AdaptiveHeader: View {
    @Environment(\.dfPlatformContext) private var platform

    var body: some View {
        if platform.horizontalSizeClass == .compact {
            DFText("Compact", scale: .headline)
        } else {
            DFText("Regular", scale: .title)
        }
    }
}
```

## DFPlatformVariant

`DFPlatformVariant` is a public `String`-backed, `Sendable`, `CaseIterable` enum with four cases: `automatic`, `compact`, `expanded` and `immersive`. It is declared in `Core/Platform/DFPlatformVariant.swift` and, as of 1.7.1, no component, environment key or modifier consumes it, so passing a variant changes nothing. Treat it as a reserved type, not a layout switch.

---

## Where components differ per platform

These are all the `#if os(...)` branches in `Sources/DesignFoundation` outside the platform files themselves.

| Component | iOS | macOS | visionOS |
|---|---|---|---|
| `.dfModal(isPresented:)` | `fullScreenCover` | `sheet` | `fullScreenCover` |
| `.dfImageGallery(...)` | `fullScreenCover`, page-style `TabView` with page dots | `sheet` | `fullScreenCover` |
| `.dfTooltip(_:)` | Long press shows the bubble; it hides after 2 s or on tap | Plain `.help(text)`; placement, delay and style are ignored | Same as iOS |
| `.dfPopup` host | No extra key handling | Popup content is focusable and Escape dismisses it | No extra key handling |
| `dfNavigationBar` | Title display mode applied; leading/trailing toolbar items use `.navigationBarLeading` / `.navigationBarTrailing` | `.navigation` / `.primaryAction` placements; standard style sets `toolbarBackground(..., for: .windowToolbar)` | Toolbar placements and bar background as iOS; no title display mode |
| `DFPicker` `.wheel` style | Wheel | Menu | Menu (wheel only on iOS and watchOS) |
| `DFDatePicker` `.wheel` style | Wheel | Graphical | Wheel |
| `DFDataTable` | Scrollable row layout | Native `Table` when `columns` is non-empty and has at most 6 columns; scrollable layout otherwise. Focusable, with Return / double-click row activation and arrow-key navigation | Scrollable row layout |
| `DFDataGrid` | Scrollable row layout | Same layout, plus focus, Return activation, arrow-key row navigation and double-click to edit | Same as iOS |

`DFSidebar`, `DFTabBar`, `DFCard`, the primitives and the rest contain no platform conditionals, so they render the same SwiftUI on every platform.

The default `DFColorTokens` initializer picks UIKit system colors on iOS/tvOS and AppKit ones otherwise (`DFColorTokens.swift`); the presets set explicit colors.

---

## Liquid Glass

All `.glass` styles are annotated `@available(iOS 26, macOS 26, *)`. There is no automatic fallback: on an earlier OS the symbol cannot be used, so gate it yourself:

```swift
struct GlassOrFilled: View {
    var body: some View {
        if #available(iOS 26, macOS 26, *) {
            DFButton("Save", style: .glass) { }
        } else {
            DFButton("Save") { }
        }
    }
}
```

The popup and toast glass styles are the one exception in how they draw: on toolchains older than the Xcode 26 SDK they render with the frosted appearance instead. See [[Liquid-Glass]].

---

## When you need a platform guard

You do not need guards to use DesignFoundation components. You need them only for your own code that calls APIs the package does not wrap, for example `WindowGroup(id:)`, `.windowStyle`, `@Environment(\.openWindow)` or AppKit/UIKit types:

```swift
struct OpenSiteButton: View {
    @Environment(\.openURL) private var openURL

    var body: some View {
        DFButton("Open site") {
            if let url = URL(string: "https://example.com") { openURL(url) }
        }
    }
}
```

`@Environment(\.openURL)` is available on all three platforms, so it needs no `#if os(macOS)` / `NSWorkspace` branch.

## Unverified

The table above is derived from reading source. It has not been checked by running each component on all three platforms.
