# Swift 6 Concurrency

DesignFoundation's `Package.swift` uses `swift-tools-version: 6.0` and turns on strict concurrency checking for the library target:

```text
swiftSettings: [
    .enableExperimentalFeature("StrictConcurrency")
]
```

This page lists the concurrency design actually present in the source, and what it means for code you write against the package. Everything below was read from `Sources/DesignFoundation` (paths given per claim).

**See also:** [[Style-System]] · [[Theming]] · [[Forms-and-Validation]] · [[Alerts-and-Toasts]]

---

## Value types are `Sendable`

The theme is plain data and is `Sendable`:

- `DFTheme` and its token structs: `DFColorTokens`, `DFSpacingTokens`, `DFRadiusTokens`, `DFShadowTokens`, `DFTypographyTokens`, `DFMaterialTokens`, `DFComponentTokens` and the per-component token structs (`Core/Theme/*.swift`).
- `DFPlatformContext` (`Core/Platform/DFPlatformContext.swift`).
- Every built-in style struct (`DFFilledButtonStyle`, `DFGlassCardStyle`, ...) is declared `: Sendable`.
- `DFFieldValidator` refines `Sendable`, and so do the five built-in validators (`Forms/Validation/DFFieldValidator.swift`).
- `DFAlertAction`, `DFAlertConfiguration` and `DFAlertActionRole` are `Sendable` (`Supplementary/Alert/DFAlert.swift`).

Because `DFTheme` is `Sendable` you can build or copy one anywhere:

```swift
struct SendableThemeDemo: View {
    var body: some View {
        Text("Theme built off the main actor")
            .task {
                let theme = await Task.detached {
                    var t = DFTheme.slateLight
                    t.colors.primary = .teal
                    return t
                }.value
                _ = theme
            }
    }
}
```

---

## Style protocols

A style protocol (`DFButtonStyle`, `DFCardStyle`, ...) declares `associatedtype Body: View` and a `makeBody(configuration:)`. The protocol itself is **not** declared `Sendable`, with one exception: `DFTextViewStyle: Sendable` (`Primitives/Text/DFTextViewStyle.swift`). Instead, the setter modifiers demand it from the value you pass:

```text
func dfButtonStyle<S: DFButtonStyle & Sendable>(_ style: S) -> some View
```

So a custom style must be a `Sendable` type (a struct with no mutable stored state is enough):

```swift
struct GlowButtonStyle: DFButtonStyle, Sendable {
    func makeBody(configuration: DFButtonStyleConfiguration) -> some View {
        configuration.label
            .padding(configuration.theme.spacing.md)
            .background(configuration.theme.colors.primary.opacity(configuration.isPressed ? 0.6 : 1))
            .clipShape(Capsule())
    }
}

struct GlowButtonDemo: View {
    var body: some View {
        DFButton("Glow") { }
            .dfButtonStyle(GlowButtonStyle())
    }
}
```

### Type erasure

The environment stores each style as an `AnyDF*Style`. These wrappers are `@unchecked Sendable`, with a comment at each declaration that the closure captures a concrete `Sendable` style and is never mutated after `init` (for example `Primitives/Button/DFButtonStyle.swift`, `Supplementary/Skeleton/DFSkeletonStyle.swift`). This is the package's main use of `@unchecked`; the only other one is a private box in `Overlays/Popup/DFPopupSupport.swift` (`UncheckedSendableBox`, used to carry a main-actor-only `AnyView` configuration across a nonisolated `init`).

### Configurations

A `DF*StyleConfiguration` that carries an `AnyView` (for example `content` or `label`) cannot be `Sendable`, and the source says so ("Not Sendable: holds AnyView", `Layouts/Card/DFCardStyle.swift`). Thirteen of the 33 configuration structs are not declared `Sendable`: popup, popover, command palette, modal, sheet, navigation bar, calendar, button, card, picker, date picker, text field and secure field. The other 20 are declared `Sendable`.

---

## Main-actor isolation

`makeBody` is `@MainActor` on the protocols whose configurations hold closures or main-actor state: 11 protocols declare `@MainActor ... func makeBody` (calendar, progress bar, empty state, rating, banner, chip, date picker, slider, quantity stepper, toggle, secure field). Additionally:

- `DFTabBarStyle` is `@MainActor` on the whole protocol, and `DFGlassTabBarStyle` too; their `init()` and the default environment value are `nonisolated` so they can be created anywhere (`Navigation/TabBar/DFTabBarStyle.swift`).
- `DFSidebarStyle` marks `makeItemBody` and `sidebarBackground` `@MainActor`.
- `DFFormState` is `@Observable @MainActor public final class` (`Forms/Validation/DFFormState.swift`).
- `DFToastQueue` is a `@MainActor` `ObservableObject`; `DFToastQueue.shared` is a `static let` (`Supplementary/Toast/DFToastQueue.swift`).
- `DFPlatformContext.current` is `@MainActor` (its `static var` reads `UIDevice`).
- Action closures are `@MainActor @Sendable`: `DFAlertAction.action`, the toast `action:` parameter, and `DFEmptyState`'s `onAction` / `onSecondaryAction`. Calling them from a view needs no `Task { @MainActor in }` wrapper.

Consequences for your code:

```swift
@MainActor
final class SaveModel {
    let form = DFFormState(fields: ["email": [DFEmailValidator()]])

    func save() {
        guard form.validate() else {
            DFToastQueue.shared.show(text: "Fix the errors", severity: .error)
            return
        }
        DFToastQueue.shared.show(text: "Saved", severity: .success)
    }
}
```

Touching `DFFormState` or `DFToastQueue` from a nonisolated context needs `await` / `MainActor.run`:

```swift
func reportFromBackground() async {
    await MainActor.run {
        DFToastQueue.shared.show(text: "Done", severity: .success)
    }
}
```

---

## Environment keys

Environment keys use `static let defaultValue` (immutable), e.g. `DFThemeKey.defaultValue = .default` (`Core/Theme/DFThemeEnvironmentKey.swift`) and each style key's default `AnyDF*Style`. There are 35 `df*` environment values in total (see [[Style-System]]). The source contains no `@preconcurrency` imports and no `nonisolated(unsafe)`; the popup support file notes that `nonisolated(unsafe)` on a struct `let` is rejected by Swift 6.0, which is why it uses the box mentioned above (this was part of the 1.7.1 Xcode 16 fix, see [[Changelog]]).

---

## Language mode in your own target

The package builds with the Swift 6.0 toolchain floor and strict checking. Your app target can be in either language mode; nothing in the public API requires Swift 6 mode. Under Swift 6 mode, the usual rules apply on top of the facts above: build custom styles as `Sendable` structs, and keep `DFFormState` and `DFToastQueue` use on the main actor.
