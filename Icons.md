# DFIcon

`DFIcon` displays an SF Symbol or a custom `Image` at a fixed square size, colored by the active `DFIconStyle`. Icons are decorative: they are hidden from accessibility.

```swift
import DesignFoundation
```

## Initializers

`Sources/DesignFoundation/Primitives/Icon/DFIcon.swift`:

```text
DFIcon(_ symbolName: String, size: CGFloat? = nil)   // SF Symbol
DFIcon(image: Image, size: CGFloat? = nil)           // custom image
```

`size` is a plain `CGFloat` in points. Resolution order: the explicit `size:` argument, then `theme.components.icon.defaultSize`, then 24. There are no `xs`…`xl` size tokens, no `color:` parameter and no rendering-mode parameter.

```swift
import SwiftUI
import DesignFoundation

struct IconBasics: View {
    var body: some View {
        HStack {
            DFIcon("star.fill")
            DFIcon("star.fill", size: 28)
            DFIcon(image: Image(systemName: "heart"), size: 16)
        }
    }
}
```

A custom `Image` is wrapped with `.resizable().scaledToFit()` and framed to `size`. Symbols are drawn the same way, so weight and rendering mode come from the symbol's default; adjust them on a surrounding view if needed.

## Styles

Apply with `.dfIconStyle(_:)` (environment key `\.dfIconStyle`). Style only changes color; a disabled environment always uses `textDisabled` at 50% opacity.

| Style | Static member | Type | Color |
|---|---|---|---|
| Standard (default) | `.standard` | `DFStandardIconStyle` | `colors.textPrimary` |
| Tinted | `.tinted` | `DFTintedIconStyle` | `colors.primary` |
| Secondary | `.secondary` | `DFSecondaryIconStyle` | `colors.textSecondary` |

```swift
import SwiftUI
import DesignFoundation

struct IconStyles: View {
    var body: some View {
        HStack {
            DFIcon("bell")
            DFIcon("bell").dfIconStyle(.tinted)
            DFIcon("bell").dfIconStyle(.secondary)
        }
    }
}
```

Apply the modifier to a container to restyle every icon inside it. `DFIconSource` (`.symbol(String)`, `.image(Image)`) and `DFIconStyleConfiguration` (`source`, `size`, `isDisabled`, `theme`) are what a custom `DFIconStyle` receives.

## Token override

`DFIconTokens` has one field, `defaultSize: CGFloat?`:

```swift
import SwiftUI
import DesignFoundation

struct SmallerIcons: View {
    var body: some View {
        var theme = DFTheme.slateLight
        theme.components.icon = DFIconTokens(defaultSize: 20)
        return DFIcon("gear").dfTheme(theme)
    }
}
```

## Accessibility

`DFIcon` applies `.accessibilityHidden(true)`. When an icon conveys meaning on its own, put the label on a wrapping view:

```swift
import SwiftUI
import DesignFoundation

struct LabeledIcon: View {
    var body: some View {
        Button { } label: { DFIcon("trash") }
            .accessibilityLabel("Delete")
    }
}
```

## Custom styles

Conform to `DFIconStyle & Sendable` and implement `makeBody(configuration:)`:

```swift
import SwiftUI
import DesignFoundation

struct DFWarningIconStyle: DFIconStyle, Sendable {
    func makeBody(configuration: DFIconStyleConfiguration) -> some View {
        Group {
            switch configuration.source {
            case .symbol(let name): Image(systemName: name).resizable().scaledToFit()
            case .image(let image): image.resizable().scaledToFit()
            }
        }
        .frame(width: configuration.size, height: configuration.size)
        .foregroundStyle(configuration.theme.colors.warning)
    }
}

extension DFIconStyle where Self == DFWarningIconStyle {
    static var warning: DFWarningIconStyle { DFWarningIconStyle() }
}

struct WarningIcon: View {
    var body: some View { DFIcon("exclamationmark.triangle").dfIconStyle(.warning) }
}
```

## Related Pages

- [[Primitives]] · [[Theming]] · [[Style-System]] · [[Badges]]
