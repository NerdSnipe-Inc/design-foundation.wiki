# Loading States

DesignFoundation ships two loading components: `DFSkeleton` for content placeholders and `DFProgressBar` for determinate and indeterminate progress. For the "nothing to show" state see [[Empty-States-and-Banners]].

**Related pages:** [[Theming]] · [[Buttons]] · [[Layout]] · [[Alerts-and-Toasts]]

```swift
import DesignFoundation
```

---

## DFSkeleton

A shimmering placeholder shape. It has no size of its own: size it with `.frame()`. There is no `width:`/`height:` initializer parameter.

```text
DFSkeleton(shape: DFSkeletonShape? = nil)

public enum DFSkeletonShape: Sendable, Equatable {
    case rectangle
    case roundedRectangle(cornerRadius: CGFloat)
    case circle
    case capsule
}
```

With `shape: nil` the skeleton is a rounded rectangle using `theme.components.skeleton.defaultCornerRadius` (falling back to 8).

```swift
struct SkeletonRow: View {
    var body: some View {
        HStack(spacing: 12) {
            DFSkeleton(shape: .circle)
                .frame(width: 40, height: 40)
            VStack(alignment: .leading, spacing: 8) {
                DFSkeleton().frame(height: 16)
                DFSkeleton().frame(width: 200, height: 12)
            }
            DFSkeleton(shape: .capsule)
                .frame(width: 80, height: 28)
        }
    }
}
```

The shimmer loops with a linear animation (default 1.4 s) that starts when the view appears. The skeleton is hidden from accessibility (`accessibilityHidden(true)`), so pair a group of skeletons with your own label if VoiceOver users need to know content is loading.

### Skeleton screen composition

```swift
struct FeedSkeleton: View {
    let isLoading: Bool

    var body: some View {
        if isLoading {
            VStack(alignment: .leading, spacing: 16) {
                ForEach(0..<3, id: \.self) { _ in
                    DFCard {
                        VStack(alignment: .leading, spacing: 8) {
                            DFSkeleton().frame(height: 120)
                            DFSkeleton().frame(height: 16)
                            DFSkeleton().frame(width: 160, height: 12)
                        }
                    }
                }
            }
        } else {
            Text("Loaded")
        }
    }
}
```

### Style and tokens

`DFSkeletonStyle` has one built-in, `DFDefaultSkeletonStyle` (`.default`), set with `.dfSkeletonStyle(_:)`. Its `makeBody(configuration:)` receives a `DFSkeletonStyleConfiguration` (`shape`, `animationPhase` 0 to 1, `theme`). `DFSkeletonTokens` (`theme.components.skeleton`) has four optional fields:

| Field | Default |
|---|---|
| `defaultCornerRadius` | 8 |
| `shimmerBaseOpacity` | 0.25 (of `colors.border`) |
| `shimmerHighlightOpacity` | 0.55 |
| `shimmerDuration` | 1.4 s |

```swift
struct SlowerShimmer: View {
    var body: some View {
        var theme = DFTheme.slateLight
        theme.components.skeleton = DFSkeletonTokens(shimmerDuration: 2.0)
        return DFSkeleton().frame(height: 16).dfTheme(theme)
    }
}
```

---

## DFProgressBar

```text
DFProgressBar(variant: DFProgressBarVariant = .linear, value: Double = 0.0, label: String? = nil)

public enum DFProgressBarVariant: Sendable, Equatable {
    case linear         // capsule track + fill, optional caption label above
    case circular       // 52 x 52 ring, optional label in the centre
    case indeterminate  // spinner (native ProgressView tinted with the primary colour), optional label
}
```

`value` is clamped to 0...1 and ignored by `.indeterminate`. The bar reports its `label` (default "Progress") as its accessibility label and the value as a percentage ("Loading" for indeterminate).

```swift
struct ProgressDemo: View {
    @State private var progress = 0.7

    var body: some View {
        VStack(spacing: 16) {
            DFProgressBar(value: progress)
            DFProgressBar(value: progress, label: "Uploading")
            DFProgressBar(variant: .circular, value: progress, label: "70%")
            DFProgressBar(variant: .indeterminate, label: "Loading")
        }
    }
}
```

### Style and tokens

One built-in style, `DFDefaultProgressBarStyle` (`.default`), set with `.dfProgressBarStyle(_:)`; `DFProgressBarStyleConfiguration` carries `variant`, `value`, `label`, `theme`. `DFProgressBarTokens.trackHeight` (`theme.components.progressBar`) sets the linear track height (default 6).

```swift
struct ThickBar: View {
    var body: some View {
        var theme = DFTheme.slateLight
        theme.components.progressBar = DFProgressBarTokens(trackHeight: 10)
        return DFProgressBar(value: 0.4).dfTheme(theme)
    }
}
```

---

DesignFoundation Pro adds chart loading skeletons and dashboard blocks: [nerdsnipe-inc.github.io/design-foundation/pro](https://nerdsnipe-inc.github.io/design-foundation/pro/).
