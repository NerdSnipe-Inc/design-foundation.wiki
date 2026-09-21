# Primitives

The primitives are the small, themed building blocks the rest of the library is composed from. Each reads `@Environment(\.dfTheme)` and a per-component style environment value, so one theme or style modifier restyles every instance below it.

```swift
import DesignFoundation
```

**Source:** `Sources/DesignFoundation/Primitives/` (plus the article helpers in `Supplementary/Article/`).

## Component map

| Component | Purpose | Style protocol | Built-in styles | Token struct | Page |
|---|---|---|---|---|---|
| `DFButton` | action button | `DFButtonStyle` | filled, outlined, ghost, tinted, glass (iOS/macOS 26) | `DFButtonTokens` | [[Buttons]] |
| `DFText` | themed text on the typography scale | `DFTextViewStyle` | standard, secondary, muted | (none; uses `theme.typography`) | [[Text-and-Typography]] |
| `DFIcon` | SF Symbol / image | `DFIconStyle` | standard, tinted, secondary | `DFIconTokens` | [[Icons]] |
| `DFBadge` | count / text / dot pill | `DFBadgeStyle` | filled, tinted, outlined, glass (iOS/macOS 26) | `DFBadgeTokens` | [[Badges]] |
| `DFAvatar` | initials or image with presence | `DFAvatarStyle` | circle, rounded, ring, glass (iOS/macOS 26) | `DFAvatarTokens` | [[Avatars]] |
| `DFDivider` | separator with optional label | `DFDividerStyle` | standard, thick, subtle | `DFDividerTokens` | [[Dividers]] |
| `DFChip` | label / icon / dismissible / selectable tag | `DFChipStyle` | filled, tinted, outlined | `DFChipTokens` | [[Chips-Ratings-and-Prices]] |
| `DFRatingView` | star or numeric rating | `DFRatingViewStyle` | stars, numeric | `DFRatingTokens` | [[Chips-Ratings-and-Prices]] |
| `DFPriceView` | currency amount with compare-at | `DFPriceViewStyle` | standard, compact | `DFPriceTokens` | [[Chips-Ratings-and-Prices]] |
| `DFAuthorView`, `DFRelativeTimeTag`, `DFInlineTagView`, `DFMetadataRow`, `DFArticleRow` | article/feed pieces | (none) | (none) | `DFArticleRowTokens` (row only) | [[Content-and-Articles]] |

Only `DFButton`, `DFBadge` and `DFAvatar` ship a glass style; each is `@available(iOS 26, macOS 26, *)` and needs an `#available` check when you deploy to iOS 18 / macOS 15.

## Quick tour

```swift
import SwiftUI
import DesignFoundation

struct PrimitivesTour: View {
    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            HStack {
                DFAvatar("JL", presence: .online)
                VStack(alignment: .leading) {
                    DFText("Jordan Lee", scale: .headline)
                    DFText("Staff Writer", scale: .caption)
                        .dfTextViewStyle(.secondary)
                }
                Spacer()
                DFBadge(text: "Pro")
            }
            DFDivider()
            HStack {
                DFIcon("star.fill").dfIconStyle(.tinted)
                DFChip("Design")
                DFRatingView(value: 4.5)
                DFPriceView(amount: 49.99)
            }
            DFButton("Follow") { }
        }
        .padding()
    }
}
```

## Shared pattern

Every primitive follows the same shape (see [[Style-System]]):

- a style protocol with `makeBody(configuration:)` and a `…StyleConfiguration` struct that carries the state plus the resolved `theme`;
- an `AnyDF…Style` erasure struct stored in an `EnvironmentValues` key (`dfButtonStyle`, `dfTextViewStyle`, `dfIconStyle`, `dfBadgeStyle`, `dfAvatarStyle`, `dfDividerStyle`, `dfChipStyle`, `dfRatingViewStyle`, `dfPriceViewStyle`);
- a `.dfXxxStyle(_:)` view modifier that requires the style to be `Sendable`;
- static shorthands such as `.outlined` or `.thick` on the protocol.

Per-component token overrides live on `DFTheme.components` (`button`, `icon`, `badge`, `avatar`, `divider`, `chip`, `rating`, `price`, `articleRow`); each field is optional and `nil` means "inherit the regular spacing/radius/typography tokens". See [[Theming]].

## Related Pages

- [[Theming]] · [[Style-System]] · [[Liquid-Glass]] · [[Getting-Started]]
