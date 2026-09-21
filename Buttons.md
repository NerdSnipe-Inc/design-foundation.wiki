# DFButton

`DFButton` is DesignFoundation's button component. It wraps a native SwiftUI `Button` around a `String` label, an optional `DFButtonRole`, and an action closure, and draws it with the active `DFButtonStyle`. Four built-in styles ship on every platform, plus a Liquid Glass style for iOS/macOS 26+.

```swift
import DesignFoundation
```

**Minimum platform:** iOS 18+, macOS 15+, visionOS 2+

---

## Quick Start

```swift
import SwiftUI
import DesignFoundation

struct SaveRow: View {
    var body: some View {
        HStack {
            DFButton("Cancel", style: .outlined) { }
            DFButton("Save") { }
        }
    }
}
```

With no style set, `DFButton` uses `.filled` (the default of the `dfButtonStyle` environment key).

---

## Initializer Reference

`DFButton` has exactly two initializers (`Sources/DesignFoundation/Primitives/Button/DFButton.swift`):

```text
DFButton(_ label: String, role: DFButtonRole? = nil, action: @escaping () -> Void)

DFButton<S: DFButtonStyle & Sendable>(_ label: String, style: S, role: DFButtonRole? = nil, action: @escaping () -> Void)
```

There is no `icon:`, `isLoading:`, `fullWidth:` or `size:` parameter. For an icon, a spinner, or any custom content, use a native `Button` with `.buttonStyle(.df(_:role:))` (see [Branding a native Button](#branding-a-native-button)).

`DFButtonRole` has two cases: `.destructive` and `.cancel`. Only `.destructive` changes the drawing (destructive color, plus the accessibility hint "Destructive action"); `.cancel` renders like a role-less button.

---

## Applying a Style

Set a style for a whole subtree with the `.dfButtonStyle(_:)` modifier (it writes the `\.dfButtonStyle` environment value), or pass `style:` to a single button. An explicit `style:` wins over the environment.

```swift
import SwiftUI
import DesignFoundation

struct StyleScopes: View {
    var body: some View {
        VStack {
            // Every DFButton in this container is outlined
            VStack {
                DFButton("Cancel") { }
                DFButton("Later") { }
            }
            .dfButtonStyle(.outlined)

            // One-off style, overriding the environment
            DFButton("Open", style: .ghost) { }
            DFButton("Delete", style: .ghost, role: .destructive) { }
        }
    }
}
```

---

## Style Variants

| Style | Static member | Type | Availability |
|---|---|---|---|
| Filled (default) | `.filled` | `DFFilledButtonStyle` | all |
| Outlined | `.outlined` | `DFOutlinedButtonStyle` | all |
| Ghost | `.ghost` | `DFGhostButtonStyle` | all |
| Tinted | `.tinted` | `DFTintedButtonStyle` | all |
| Glass | `.glass` | `DFGlassButtonStyle` | `@available(iOS 26, macOS 26, *)` |

- **Filled** — `interactiveFill` background (`destructive` for the destructive role), white label, `radius.md` corners. Pressed: 75% opacity and a 0.97 scale. Disabled: `interactiveDisabled` fill and `textDisabled` label.
- **Outlined** — 1.5 pt stroke and label in `primary` (`destructive` for the destructive role); no fill. Disabled: 50% opacity, `border` stroke.
- **Ghost** — label only, in `primary` or `destructive`; pressed 60% opacity, disabled 50%.
- **Tinted** — label in `primary` (or `destructive`) on a 15% tint of that color (25% while pressed).
- **Glass** — `textPrimary` label on `theme.materials.elevatedMaterial` with a hairline white stroke. If `theme.materials.preferLiquidGlass` is `false` it uses the flat `surface` color and no stroke instead.

All styles read `theme.components.button` (`DFButtonTokens`: `cornerRadius`, `horizontalPadding`, `verticalPadding`, `labelStyle`), falling back to `radius.md`, `spacing.lg`, `spacing.md` and `typography.label`. Ghost has no background, so it ignores `cornerRadius`.

### Glass availability

`.glass` is declared `@available(iOS 26, macOS 26, *)`. It is not a silent fallback: on iOS 18 / macOS 15 you must gate the call yourself.

```swift
import SwiftUI
import DesignFoundation

struct GlassAware: View {
    var body: some View {
        if #available(iOS 26, macOS 26, *) {
            DFButton("Continue", style: .glass) { }
        } else {
            DFButton("Continue", style: .tinted) { }
        }
    }
}
```

See [[Liquid-Glass]].

---

## Button Roles

```swift
import SwiftUI
import DesignFoundation

struct Roles: View {
    var body: some View {
        VStack {
            DFButton("Delete account", role: .destructive) { }
            DFButton("Remove", style: .outlined, role: .destructive) { }
            DFButton("Dismiss", style: .ghost, role: .cancel) { }
        }
    }
}
```

---

## Disabled State

The style reads `@Environment(\.isEnabled)` through the button style, so the standard SwiftUI `.disabled(_:)` modifier works.

```swift
import SwiftUI
import DesignFoundation

struct SubmitForm: View {
    @State private var name = ""

    var body: some View {
        DFButton("Submit") { }
            .disabled(name.isEmpty)
    }
}
```

---

## Full-Width Buttons

`DFButton` takes a `String` label and draws it content-sized. To make the fill span the container, brand a native `Button` whose label uses `frame(maxWidth: .infinity)` (the style's padding and background wrap that label):

```swift
import SwiftUI
import DesignFoundation

struct FullWidth: View {
    var body: some View {
        Button {
        } label: {
            Text("Continue").frame(maxWidth: .infinity)
        }
        .buttonStyle(.df(.filled))
    }
}
```

---

## Branding a native Button

`ButtonStyle.df(_:role:)` (a static member on `ButtonStyle where Self == DFBrandedButtonStyle`) applies any DF style to a native `Button`, keeping its real content — icons, `Label`, custom layouts.

```swift
import SwiftUI
import DesignFoundation

struct IconButtons: View {
    var body: some View {
        VStack {
            Button {
            } label: {
                Label("Save", systemImage: "checkmark")
            }
            .buttonStyle(.df(.outlined))

            Button {
            } label: {
                Label("Delete", systemImage: "trash")
            }
            .buttonStyle(.df(.filled, role: .destructive))
        }
    }
}
```

A loading state has no built-in support; compose it yourself:

```swift
import SwiftUI
import DesignFoundation

struct LoadingButton: View {
    @State private var isLoading = false

    var body: some View {
        Button {
            isLoading = true
        } label: {
            HStack {
                if isLoading { ProgressView() }
                Text("Save")
            }
        }
        .buttonStyle(.df(.filled))
        .disabled(isLoading)
    }
}
```

---

## Accessibility

- The button is a real SwiftUI `Button`, so VoiceOver, keyboard focus and `.disabled` behave natively; the label text is the accessibility label.
- The destructive role adds the accessibility hint "Destructive action".
- The press animation (scale/opacity) is suppressed when Reduce Motion is on (`isPressed` is forced to `false` in `DFBrandedButtonStyle`).

---

## Custom Button Styles

Conform to `DFButtonStyle` and implement `makeBody(configuration:)`. `DFButtonStyleConfiguration` exposes `label: AnyView`, `isPressed`, `isDisabled`, `role: DFButtonRole?` and `theme: DFTheme`. To pass it to `.dfButtonStyle(_:)` or `style:` the type must also be `Sendable`.

```swift
import SwiftUI
import DesignFoundation

struct DFCapsuleButtonStyle: DFButtonStyle, Sendable {
    func makeBody(configuration: DFButtonStyleConfiguration) -> some View {
        configuration.label
            .font(configuration.theme.typography.label.font)
            .foregroundStyle(.white)
            .padding(.horizontal, configuration.theme.spacing.lg)
            .padding(.vertical, configuration.theme.spacing.sm)
            .background(Capsule().fill(configuration.role == .destructive
                ? configuration.theme.colors.destructive
                : configuration.theme.colors.primary))
            .opacity(configuration.isDisabled ? 0.5 : (configuration.isPressed ? 0.8 : 1))
    }
}

extension DFButtonStyle where Self == DFCapsuleButtonStyle {
    static var capsule: DFCapsuleButtonStyle { DFCapsuleButtonStyle() }
}

struct CapsuleDemo: View {
    var body: some View {
        DFButton("Buy") { }
            .dfButtonStyle(.capsule)
    }
}
```

`AnyDFButtonStyle` is the type-erased wrapper stored in the environment. See [[Style-System]] for the shared style pattern.

---

## Related Pages

- [[Getting-Started]] — installation and scene root setup
- [[Theming]] — token reference and presets
- [[Style-System]] — the style protocol pattern
- [[Overlays-and-Feedback]] — alerts, toasts, modals and sheets
- [[Text-Fields-and-Inputs]] — text inputs
