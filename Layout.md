# Layout

This page covers DesignFoundation's layout containers: `DFCard`, `DFEntityRow`, `DFEntityCard`, `DFGrid`, `DFCarousel`, and the `.dfBottomBar` modifier. For navigation containers see [[Navigation]]. For list and table components see [[Lists-Tables-and-Data]]. For the price summary component see [[Chips-Ratings-and-Prices]]. Spacing and surface tokens referenced here are documented in [[Theming]].

```swift
import DesignFoundation
```

---

## DFCard

`DFCard` is a themed surface container. It wraps any content in a styled background, and becomes interactive (press-scale animation, `.isButton` accessibility trait) when you pass an `action`.

```text
public struct DFCard<Content: View>: View {
    public init(action: (() -> Void)? = nil, @ViewBuilder content: () -> Content)
}
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `action` | `(() -> Void)?` | `nil` | Tap handler. When non-nil the card is interactive and scales to 0.98 while pressed (skipped under Reduce Motion). When `nil`, no gesture is attached, so a card inside a `ScrollView` never blocks scrolling. |
| `content` | `@ViewBuilder () -> Content` | required | Card content. |

There is no `padding:` parameter. Padding comes from the style, which reads `theme.components.card.padding` and falls back to `theme.spacing.lg`.

```swift
struct ProfileCard: View {
    var body: some View {
        DFCard {
            VStack(alignment: .leading, spacing: 8) {
                DFText("Jordan Lee", scale: .headline)
                DFText("Staff Writer", scale: .caption)
            }
        }
    }
}

struct TappableCard: View {
    var body: some View {
        DFCard(action: { print("opened") }) {
            Text("Tap me")
        }
    }
}
```

A disabled environment (`.disabled(true)`) renders the card at 0.5 opacity and ignores taps.

### Card styles

| Style | Static shorthand | Appearance | Availability |
|---|---|---|---|
| `DFElevatedCardStyle` (default) | `.elevated` | `surface` fill, 1 pt hairline border at 70% opacity, `theme.shadows.md` shadow | all |
| `DFOutlinedCardStyle` | `.outlined` | `surface` fill, 1 pt `border` stroke, no shadow | all |
| `DFFilledCardStyle` | `.filled` | flat `surfaceElevated` fill | all |
| `DFGlassCardStyle` | `.glass` | `theme.materials.surfaceMaterial` fill with a hairline highlight when `theme.materials.preferLiquidGlass` is true, otherwise the `surface` colour | `@available(iOS 26, macOS 26, *)` |

Corner radius is `theme.components.card.cornerRadius ?? theme.radius.lg` in every style.

```swift
struct CardStyles: View {
    var body: some View {
        VStack {
            DFCard { Text("Elevated (default)") }
            DFCard { Text("Outlined") }.dfCardStyle(.outlined)
            DFCard { Text("Filled") }.dfCardStyle(.filled)
        }
    }
}

struct GlassCards: View {
    var body: some View {
        if #available(iOS 26, macOS 26, *) {
            DFCard { Text("Glass") }.dfCardStyle(.glass)
        } else {
            DFCard { Text("Fallback") }.dfCardStyle(.filled)
        }
    }
}
```

`.dfCardStyle(_:)` takes any `DFCardStyle & Sendable` and sets it through the `\.dfCardStyle` environment value (type `AnyDFCardStyle`), so one call on a container styles every descendant card.

### Token overrides

```swift
struct RoomierCards: View {
    var body: some View {
        var theme = DFTheme.slateLight
        theme.components.card = DFCardTokens(cornerRadius: 8, padding: 20)
        return DFCard { Text("Custom tokens") }.dfTheme(theme)
    }
}
```

`DFCardTokens` has two optional fields, `cornerRadius` and `padding`; `nil` inherits from the theme.

### Custom card style

Conform to `DFCardStyle` and implement `makeBody(configuration:)`. `DFCardStyleConfiguration` exposes `content: AnyView`, `isPressed`, `isDisabled`, `isInteractive`, and `theme`.

```swift
struct DashedCardStyle: DFCardStyle, Sendable {
    func makeBody(configuration: DFCardStyleConfiguration) -> some View {
        let theme = configuration.theme
        return configuration.content
            .padding(theme.spacing.lg)
            .overlay(
                RoundedRectangle(cornerRadius: theme.radius.md)
                    .strokeBorder(theme.colors.border, style: StrokeStyle(lineWidth: 1, dash: [4]))
            )
            .opacity(configuration.isDisabled ? 0.5 : 1)
    }
}

struct DashedCardDemo: View {
    var body: some View {
        DFCard { Text("Dashed") }.dfCardStyle(DashedCardStyle())
    }
}
```

---

## DFEntityRow and DFEntityCard

Content-rich summary shapes for contacts, orders, and search results. Unlike `DFListRow` (arbitrary leading/trailing views, see [[Lists-Tables-and-Data]]), these use a fixed vocabulary of media and trailing content.

```swift
public enum DFEntityMedia: Sendable {
    case systemImage(String)      // tinted SF Symbol in a circle
    case avatarInitials(String)   // DFAvatar with initials
}

public enum DFEntityTrailing: Sendable {
    case text(String)
    case badge(String)            // DFBadge(text:)
    case chevron
}
```

```text
public init(
    media: DFEntityMedia? = nil,
    title: String,
    subtitle: String? = nil,
    trailing: DFEntityTrailing? = nil,
    onTap: (@MainActor @Sendable () -> Void)? = nil    // DFEntityRow
)
// DFEntityCard has the same parameters, with onTap: (() -> Void)? = nil
```

`DFEntityRow` is a horizontal row (media, title/subtitle, trailing). With `onTap` it is wrapped in a plain `Button`. `DFEntityCard` is the vertical tile sibling: media on top, text below, wrapped in a `DFCard` (so it follows `.dfCardStyle`). On `DFEntityCard`, `.chevron` trailing renders nothing.

```swift
struct EntityDemo: View {
    var body: some View {
        VStack {
            DFEntityRow(media: .avatarInitials("JL"), title: "Jordan Lee",
                        subtitle: "jordan@acme.com", trailing: .chevron)
            DFEntityRow(media: .systemImage("shippingbox.fill"), title: "Order #1042",
                        trailing: .badge("Shipped"), onTap: { })
            DFEntityCard(media: .systemImage("laptopcomputer"), title: "Laptop Stand",
                         subtitle: "$49.99", trailing: .text("In stock"))
        }
    }
}
```

Tokens: `theme.components.entityRow` (`DFEntityRowTokens.mediaSize`, default 40) and `theme.components.entityCard` (`DFEntityCardTokens.mediaHeight`, default 120).

---

## DFGrid

A themed `LazyVGrid` wrapper.

```text
public enum DFGridColumns: Sendable {
    case fixed(Int)                    // equal-width columns (minimum 1)
    case adaptive(minWidth: CGFloat)   // as many as fit
}

DFGrid(columns: DFGridColumns = .fixed(2), spacing: CGFloat? = nil, @ViewBuilder content: () -> Content)
```

Spacing is `spacing ?? theme.components.grid.spacing ?? theme.spacing.sm` (`DFGridTokens.spacing`).

```swift
struct GridDemo: View {
    var body: some View {
        ScrollView {
            DFGrid(columns: .adaptive(minWidth: 140)) {
                ForEach(0..<6, id: \.self) { i in
                    DFEntityCard(media: .systemImage("photo"), title: "Item \(i)")
                }
            }
        }
    }
}
```

---

## DFCarousel

A themed horizontal `ScrollView`. There is no built-in paging or page indicator; compose a `TabView` with a page style if you need snap-to-page.

```text
DFCarousel(spacing: CGFloat? = nil, showsIndicators: Bool = false, @ViewBuilder content: () -> Content)
```

Spacing is `spacing ?? theme.components.carousel.spacing ?? theme.spacing.sm` (`DFCarouselTokens.spacing`).

```swift
struct CarouselDemo: View {
    var body: some View {
        DFCarousel(spacing: 12) {
            ForEach(0..<5, id: \.self) { i in
                DFEntityCard(media: .systemImage("star"), title: "Slide \(i)")
                    .frame(width: 140)
            }
        }
    }
}
```

---

## dfBottomBar

`View.dfBottomBar(content:)` pins a view (a checkout total, a "Continue" button) under the modified view on a `surface` background with a 0.5 pt `border` outline. The modified view and the bar are stacked in a `VStack`.

```text
func dfBottomBar<Content: View>(@ViewBuilder content: @escaping () -> Content) -> some View
```

Padding is `theme.components.bottomContainer.padding ?? theme.spacing.md` and corner radius `theme.components.bottomContainer.cornerRadius ?? theme.radius.lg` (`DFBottomContainerTokens`).

```swift
struct CheckoutScreen: View {
    var body: some View {
        ScrollView { Text("Cart contents") }
            .dfBottomBar {
                DFButton("Continue") { }
            }
    }
}
```

---

DesignFoundation Pro ships dashboard stat cards, metric grids, and full vertical screens composed from these primitives. See [nerdsnipe-inc.github.io/design-foundation/pro](https://nerdsnipe-inc.github.io/design-foundation/pro/).
