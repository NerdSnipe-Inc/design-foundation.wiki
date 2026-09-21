# Chips, Ratings and Prices

Four small value components: `DFChip` (tags and filters), `DFRatingView`, `DFPriceView` and `DFPriceSummaryView`.

```swift
import DesignFoundation
```

---

## DFChip

`Sources/DesignFoundation/Primitives/Chip/`

```text
DFChip(_ variant: DFChipVariant, isSelected: Bool = false)
DFChip(_ text: String)                       // == DFChip(.label(text))
```

`DFChipVariant` cases:

| Case | Behavior |
|---|---|
| `.label(String)` | static text pill |
| `.labelWithIcon(String, systemImage: String)` | text with a leading SF Symbol |
| `.dismissible(String, onDismiss: @MainActor @Sendable () -> Void)` | shows a trailing "xmark"; the whole chip is a button that calls `onDismiss` |
| `.selectable(String)` | selectable look, driven by `isSelected` |

`.selectable` does not toggle by itself: `DFChip` has no binding and no tap action for it, so wrap it in your own `Button` or `.onTapGesture` and flip your own state.

```swift
import SwiftUI
import DesignFoundation

struct ChipDemo: View {
    @State private var tags = ["Swift", "iOS"]
    @State private var selected = false

    var body: some View {
        VStack {
            DFChip("Label")
            DFChip(.labelWithIcon("Filter", systemImage: "line.3.horizontal.decrease"))
            ForEach(tags, id: \.self) { tag in
                DFChip(.dismissible(tag, onDismiss: { tags.removeAll { $0 == tag } }))
            }
            DFChip(.selectable("Option"), isSelected: selected)
                .dfChipStyle(.tinted)
                .onTapGesture { selected.toggle() }
        }
    }
}
```

**Styles** (`.dfChipStyle(_:)`, key `\.dfChipStyle`):

| Style | Type | Unselected | Selected |
|---|---|---|---|
| `.filled` (default) | `DFFilledChipStyle` | `surfaceElevated` fill, `textPrimary` | `primary` fill, white text |
| `.tinted` | `DFTintedChipStyle` | 15% `primary` fill | 30% `primary` fill |
| `.outlined` | `DFOutlinedChipStyle` | `border` stroke (1 pt) | `primary` stroke (1.5 pt) and text |

**Tokens** — `DFChipTokens`: `cornerRadius` (default `radius.full`), `horizontalPadding` (`spacing.sm`), `verticalPadding` (`spacing.xs`), `iconSpacing` (`spacing.xs`).

**Accessibility** — labels are the text (`"<text>, dismiss"` for dismissible); dismissible and selectable chips carry the button trait, plus `isSelected` when selected.

`DFChip` is distinct from `DFInlineTagView` (a decorative pill, see [[Content-and-Articles]]).

---

## DFRatingView

`Sources/DesignFoundation/Primitives/Rating/`

```text
DFRatingView(value: Double, maxValue: Int = 5, allowsHalfStars: Bool = true, mode: DFRatingMode = .readOnly)
```

`DFRatingMode` is `.readOnly` or `.interactive(onChange: @MainActor @Sendable (Double) -> Void)`.

```swift
import SwiftUI
import DesignFoundation

struct RatingDemo: View {
    @State private var stars = 3.0

    var body: some View {
        VStack {
            DFRatingView(value: 4.5)
            DFRatingView(value: 4.8).dfRatingViewStyle(.numeric)
            DFRatingView(value: stars, mode: .interactive(onChange: { stars = $0 }))
        }
    }
}
```

- `allowsHalfStars` controls how a fractional value fills stars (half filled at 0.5 and above). In interactive mode a tap on star *n* reports the whole number *n*; VoiceOver's adjustable increment/decrement steps by 0.5 (or 1 if `allowsHalfStars` is `false`).
- **Styles** (`.dfRatingViewStyle(_:)`): `.stars` (`DFStarsRatingStyle`, default; `warning`-colored stars, empty ones in `border`) and `.numeric` (`DFNumericRatingStyle`; the number followed by one star).
- **Tokens** — `DFRatingTokens`: `starSize` (default 16), `spacing` (default `spacing.xs`).
- Accessibility: label "Rating", value "<n> out of <max> stars".

---

## DFPriceView

`Sources/DesignFoundation/Primitives/Price/`

```text
DFPriceView(amount: Decimal, currencyCode: String = "USD", compareAtAmount: Decimal? = nil)
```

Amounts are formatted with `Decimal.formatted(.currency(code:))`, so output follows the current locale. `compareAtAmount` is drawn struck through in `textSecondary`.

```swift
import SwiftUI
import DesignFoundation

struct PriceDemo: View {
    var body: some View {
        VStack(alignment: .leading) {
            DFPriceView(amount: 49.99)
            DFPriceView(amount: 34.99, compareAtAmount: 49.99).dfPriceViewStyle(.compact)
            DFPriceView(amount: 29, currencyCode: "EUR")
        }
    }
}
```

- **Styles** (`.dfPriceViewStyle(_:)`): `.standard` (`DFStandardPriceViewStyle`, default; amount in `typography.body`) and `.compact` (`DFCompactPriceViewStyle`; amount in `typography.caption`).
- **Tokens** — `DFPriceTokens`: `spacing` (gap between amount and compare-at text, default `spacing.xs`).
- Accessibility: the amount, or "<amount>, was <compare-at>".

---

## DFPriceSummaryView

`Sources/DesignFoundation/Layouts/PriceSummary/` — a column of label/amount rows.

```text
DFPriceLineItem(id: String = UUID().uuidString, label: String, amount: Decimal, emphasis: DFPriceLineItemEmphasis = .normal)
DFPriceSummaryView(lineItems: [DFPriceLineItem], currencyCode: String = "USD")
```

`DFPriceLineItemEmphasis` is `.normal` or `.total`. A `.total` row gets a divider above it, a `headline` label and a standard-style price; normal rows use a `body` label and the compact price style.

```swift
import SwiftUI
import DesignFoundation

struct OrderSummary: View {
    var body: some View {
        DFPriceSummaryView(lineItems: [
            DFPriceLineItem(label: "Subtotal", amount: 89.97),
            DFPriceLineItem(label: "Shipping", amount: 4.99),
            DFPriceLineItem(label: "Total", amount: 94.96, emphasis: .total),
        ])
    }
}
```

**Tokens** — `DFPriceSummaryTokens`: `rowSpacing` (default `spacing.xs`).

---

## Custom styles

Chip, rating and price styles follow the same protocol pattern as [[Buttons]]: `DFChipStyle`, `DFRatingViewStyle` (both `@MainActor makeBody`) and `DFPriceViewStyle`, each with a configuration struct (`DFChipStyleConfiguration`, `DFRatingStyleConfiguration`, `DFPriceStyleConfiguration`) and an `AnyDF…Style` erasure. See [[Style-System]].

## Related Pages

- [[Primitives]] · [[Badges]] · [[Content-and-Articles]] · [[Theming]]
