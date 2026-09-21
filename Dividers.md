# DFDivider

`DFDivider` is a horizontal or vertical separator line drawn in the theme's `border` color, with an optional centered label for horizontal dividers.

```swift
import DesignFoundation
```

## Initializer

`Sources/DesignFoundation/Primitives/Divider/DFDivider.swift`:

```text
DFDivider(orientation: DFDividerOrientation = .horizontal, label: String? = nil)
```

`DFDividerOrientation` has `.horizontal` and `.vertical`. The label is only drawn by the `.standard` style, and only for horizontal dividers. Dividers are hidden from accessibility.

```swift
import SwiftUI
import DesignFoundation

struct Separators: View {
    var body: some View {
        VStack {
            DFText("Above")
            DFDivider()
            DFText("Below")

            DFDivider(label: "or")

            HStack {
                DFText("Left")
                DFDivider(orientation: .vertical).frame(height: 24)
                DFText("Right")
            }
        }
    }
}
```

## Styles

Apply with `.dfDividerStyle(_:)` (environment key `\.dfDividerStyle`).

| Style | Static member | Type | Look |
|---|---|---|---|
| Standard (default) | `.standard` | `DFStandardDividerStyle` | `colors.border`, width `theme.components.divider.lineWidth ?? 1`; draws the label if given |
| Thick | `.thick` | `DFThickDividerStyle` | `colors.border`, 2 pt; ignores the label |
| Subtle | `.subtle` | `DFSubtleDividerStyle` | `colors.border` at 40% opacity, 1 pt; ignores the label |

There is no gradient, dashed or glass divider style.

```swift
import SwiftUI
import DesignFoundation

struct DividerStyles: View {
    var body: some View {
        VStack {
            DFDivider()
            DFDivider().dfDividerStyle(.thick)
            DFDivider().dfDividerStyle(.subtle)
        }
    }
}
```

## Token override

`DFDividerTokens` has one field, `lineWidth: CGFloat?`, used by the standard style:

```swift
import SwiftUI
import DesignFoundation

struct HairlineDividers: View {
    var body: some View {
        var theme = DFTheme.slateLight
        theme.components.divider = DFDividerTokens(lineWidth: 0.5)
        return DFDivider().dfTheme(theme)
    }
}
```

## Custom styles

Conform to `DFDividerStyle & Sendable` (`makeBody(configuration:)`, where the configuration has `orientation`, `label`, `theme`). `AnyDFDividerStyle` is the erased environment value. See [[Style-System]].

## Related Pages

- [[Primitives]] · [[Theming]] · [[Style-System]]
