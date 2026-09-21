# DFBadge

`DFBadge` is a small pill for counts, short status text, or a bare status dot.

```swift
import DesignFoundation
```

## Initializers

`Sources/DesignFoundation/Primitives/Badge/DFBadge.swift`:

```text
DFBadge(_ variant: DFBadgeVariant)
DFBadge(count: Int)       // == DFBadge(.numeric(count))
DFBadge(text: String)     // == DFBadge(.text(text))
```

`DFBadgeVariant` has three cases: `.numeric(Int)`, `.dot`, `.text(String)`. There is no `color:` parameter and no `.dot` convenience initializer — write `DFBadge(.dot)`. Badge color comes from the style, which reads the theme.

```swift
import SwiftUI
import DesignFoundation

struct BadgeVariants: View {
    var body: some View {
        HStack {
            DFBadge(count: 3)
            DFBadge(text: "New")
            DFBadge(.dot)
            DFBadge(.numeric(120))   // shows "99+"
        }
    }
}
```

Numeric values above 99 render as `99+`. Zero and negative counts are drawn as-is (no automatic hiding); hide the badge yourself:

```swift
import SwiftUI
import DesignFoundation

struct InboxBadge: View {
    let unread = 0

    var body: some View {
        HStack {
            DFText("Inbox")
            if unread > 0 { DFBadge(count: unread) }
        }
    }
}
```

## Styles

Apply with `.dfBadgeStyle(_:)` (environment key `\.dfBadgeStyle`).

| Style | Static member | Type | Availability | Look |
|---|---|---|---|---|
| Filled (default) | `.filled` | `DFFilledBadgeStyle` | all | `primary` capsule, white label; dot is a filled 8 pt circle |
| Tinted | `.tinted` | `DFTintedBadgeStyle` | all | 15% `primary` capsule, `primary` label |
| Outlined | `.outlined` | `DFOutlinedBadgeStyle` | all | `border` stroke, `textPrimary` label |
| Glass | `.glass` | `DFGlassBadgeStyle` | `@available(iOS 26, macOS 26, *)` | `theme.materials.surfaceMaterial` capsule with hairline stroke; flat `surface` when `preferLiquidGlass` is `false` |

Labels use `typography.label`. Because `.glass` is availability-annotated it needs an `#available` check on older deployment targets:

```swift
import SwiftUI
import DesignFoundation

struct BadgeStyles: View {
    var body: some View {
        HStack {
            DFBadge(text: "Pro").dfBadgeStyle(.filled)
            DFBadge(text: "Pro").dfBadgeStyle(.tinted)
            DFBadge(text: "Pro").dfBadgeStyle(.outlined)
            if #available(iOS 26, macOS 26, *) {
                DFBadge(text: "Pro").dfBadgeStyle(.glass)
            }
        }
    }
}
```

## Token override

`DFBadgeTokens` has `cornerRadius`, `horizontalPadding` and `verticalPadding` (all `CGFloat?`). The built-in styles read `horizontalPadding` (default `spacing.xs`) and `verticalPadding` (default 2); they draw a `Capsule`, so `cornerRadius` is available to custom styles but not read by the built-ins.

```swift
import SwiftUI
import DesignFoundation

struct RoomyBadge: View {
    var body: some View {
        var theme = DFTheme.slateLight
        theme.components.badge = DFBadgeTokens(horizontalPadding: 10, verticalPadding: 4)
        return DFBadge(text: "Beta").dfTheme(theme)
    }
}
```

## Overlaying a badge

`DFBadge` does not position itself. Use a standard SwiftUI overlay:

```swift
import SwiftUI
import DesignFoundation

struct BellWithBadge: View {
    var body: some View {
        DFIcon("bell")
            .overlay(alignment: .topTrailing) {
                DFBadge(count: 4).offset(x: 8, y: -8)
            }
    }
}
```

## Accessibility

The badge is a single static-text element. Its label is `"<n> notifications"` for numeric badges, the text itself for text badges, and `"indicator"` for dots. If that wording does not fit your context, wrap the badge in a view with your own `.accessibilityLabel`.

## Custom styles

Conform to `DFBadgeStyle & Sendable`; the configuration has `variant: DFBadgeVariant` and `theme`.

```swift
import SwiftUI
import DesignFoundation

struct DFSquareBadgeStyle: DFBadgeStyle, Sendable {
    func makeBody(configuration: DFBadgeStyleConfiguration) -> some View {
        let theme = configuration.theme
        let text: String
        switch configuration.variant {
        case .numeric(let n): text = "\(n)"
        case .text(let s): text = s
        case .dot: text = ""
        }
        return Text(text)
            .font(theme.typography.caption.font)
            .foregroundStyle(.white)
            .padding(.horizontal, theme.spacing.xs)
            .background(RoundedRectangle(cornerRadius: 4).fill(theme.colors.accent))
    }
}

extension DFBadgeStyle where Self == DFSquareBadgeStyle {
    static var square: DFSquareBadgeStyle { DFSquareBadgeStyle() }
}

struct SquareBadgeDemo: View {
    var body: some View { DFBadge(count: 2).dfBadgeStyle(.square) }
}
```

## Related Pages

- [[Primitives]] · [[Chips-Ratings-and-Prices]] (`DFChip`, for selectable/dismissible tags) · [[Theming]] · [[Style-System]] · [[Liquid-Glass]]
