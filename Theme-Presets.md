# Theme Presets

DesignFoundation ships **five** theme presets: `.slate`, `.aurora`, `.copper`, `.sage` and `.garnet`. Each is a `DFThemePreset`, a light/dark pair, which makes **ten** ready-made `DFTheme` values. Every value on this page is read from `Sources/DesignFoundation/Core/Theme/Presets/`. Hex codes are the source RGB floats rounded to 8-bit.

Related pages: [[Theming]] for the token API, [[Style-System]] for component styles, [[Liquid-Glass]] for `.glass`.

---

## Applying Presets

### Auto-resolving modifier

`.dfThemePreset(_:)` picks `light` or `dark` from the environment `colorScheme`:

```swift
struct AppRoot: View {
    var body: some View {
        Text("Hello")
            .dfThemePreset(.copper)
    }
}
```

### Forcing a specific variant

Use `.dfTheme(_:)` with one of the ten static themes on `DFTheme`:

| Preset | Light | Dark |
|---|---|---|
| Slate | `DFTheme.slateLight` | `DFTheme.slateDark` |
| Aurora | `DFTheme.auroraLight` | `DFTheme.auroraDark` |
| Copper | `DFTheme.copperLight` | `DFTheme.copperDark` |
| Sage | `DFTheme.sageLight` | `DFTheme.sageDark` |
| Garnet | `DFTheme.garnetLight` | `DFTheme.garnetDark` |

```swift
struct DarkOnly: View {
    var body: some View {
        Text("Always dark")
            .dfTheme(.garnetDark)
    }
}
```

`DFThemePreset` also exposes `light`, `dark` and `resolve(for: ColorScheme) -> DFTheme` if you need the value itself.

### Sub-tree override

```swift
struct Mixed: View {
    var body: some View {
        VStack {
            DFButton("App preset") { }
            DFButton("Aurora section") { }
                .dfThemePreset(.aurora)
        }
        .dfThemePreset(.slate)
    }
}
```

### Runtime switching

`DFThemePreset` is a plain value, so keep it in `@State` (or your own model) and pass it to the modifier:

```swift
struct Switcher: View {
    enum Choice: String, CaseIterable, Identifiable {
        case slate, aurora, copper, sage, garnet
        var id: String { rawValue }
        var preset: DFThemePreset {
            switch self {
            case .slate: .slate
            case .aurora: .aurora
            case .copper: .copper
            case .sage: .sage
            case .garnet: .garnet
            }
        }
    }

    @State private var choice: Choice = .slate

    var body: some View {
        VStack {
            Picker("Preset", selection: $choice) {
                ForEach(Choice.allCases) { Text($0.rawValue.capitalized).tag($0) }
            }
            DFButton("Themed button") { }
        }
        .dfThemePreset(choice.preset)
    }
}
```

---

## What a Preset Changes

All presets change `colors`; Aurora, Copper, Sage and Garnet also change `radius` and `shadows`. **No preset changes** `typography`, `spacing`, `animation`, `components` or `materials`; those stay at their defaults. Every preset color set has `respectsColorScheme: false`. Slate uses the default radius and shadows.

| Preset | radius `sm` / `md` / `lg` | shadow `sm` (opacity, radius, y) | shadow `md` | shadow `lg` |
|---|---|---|---|---|
| Default | 4 / 8 / 12 | 8%, 4, 2 | 12%, 8, 4 | 18%, 16, 8 |
| Slate | 4 / 8 / 12 (default) | default | default | default |
| Aurora | 4 / 10 / 16 | 6%, 6, 2 | 8%, 12, 4 | 12%, 20, 6 |
| Copper | 3 / 6 / 10 | 12%, 3, 3 | 16%, 6, 5 | 22%, 12, 10 |
| Sage | 6 / 12 / 18 | 4%, 8, 1 | 6%, 16, 3 | 10%, 24, 5 |
| Garnet | 4 / 6 / 8 | 8%, 2, 1 | 12%, 6, 3 | 18%, 12, 6 |

`radius.none` is 0 and `radius.full` is 9999 in every preset; `shadows.none` is `.none`.

## Slate

Cool blue-grey; the default choice for professional and productivity interfaces. Uses default radius and shadows.

| Token | Light | Dark |
|---|---|---|
| `primary` | `#1C3D5A` | `#64B5F6` |
| `secondary` | `#546E7A` | `#78909C` |
| `accent` | `#386DC3` | `#82C4FF` |
| `interactiveFill` | `#1E3D7D` | `#64B5F6` |
| `background` | `#E4E7EB` | `#0F1923` |
| `surface` | `#ECEEF1` | `#1C2B3A` |
| `surfaceElevated` | `#F5F6F8` | `#243447` |
| `textPrimary` | `#0D1B2A` | `#E8F0F8` |
| `textSecondary` | `#546E7A` | `#90A4AE` |
| `border` | `#C2CCD6` | `#2E4057` |
| `destructive` / `success` / `warning` / `info` | `#E53935` / `#2E7D32` / `#F57C00` / `#0277BD` | `#EF5350` / `#66BB6A` / `#FFA726` / `#29B6F6` |

## Aurora

Vibrant violet with soft, diffuse shadows; for creative and expressive UIs.

| Token | Light | Dark |
|---|---|---|
| `primary` (= `interactiveFill`) | `#6C47FF` | `#A78BFA` |
| `secondary` | `#9B72CF` | `#7C6BAD` |
| `accent` | `#A78BFA` | `#C4B5FD` |
| `background` | `#FAFAFA` | `#0D0A1E` |
| `surface` | `#F3F0FF` | `#1A1535` |
| `surfaceElevated` | `#FFFFFF` | `#241D47` |
| `textPrimary` | `#1A0A4F` | `#EDE9FF` |
| `textSecondary` | `#6B5FA0` | `#9D8FD4` |
| `border` | `#D9D1F5` | `#2E2557` |
| `destructive` / `success` / `warning` / `info` | `#E53935` / `#2E7D32` / `#F57C00` / `#6C47FF` | `#EF5350` / `#66BB6A` / `#FFA726` / `#A78BFA` |

## Copper

Warm earth tones with tight radii and strong, low-blur shadows.

| Token | Light | Dark |
|---|---|---|
| `primary` (= `interactiveFill`) | `#C4622D` | `#F4A261` |
| `secondary` | `#8D6E63` | `#A1887F` |
| `accent` | `#E8894B` | `#FFB74D` |
| `background` | `#FBF8F5` | `#1A1008` |
| `surface` | `#F5EDE3` | `#2C1F12` |
| `surfaceElevated` | `#FFFAF6` | `#3D2C1C` |
| `textPrimary` | `#2C1810` | `#FFF3E8` |
| `textSecondary` | `#8D6E63` | `#BFA090` |
| `border` | `#E3D0C3` | `#4A3020` |
| `destructive` / `success` / `warning` / `info` | `#C62828` / `#2E7D32` / `#E65100` / `#1565C0` | `#EF5350` / `#66BB6A` / `#FFA726` / `#64B5F6` |

## Sage

Natural green with generous radii and very subtle, wide shadows; a calm aesthetic.

| Token | Light | Dark |
|---|---|---|
| `primary` (= `interactiveFill`) | `#2D6A4F` | `#74C69D` |
| `secondary` | `#52796F` | `#6B9E8F` |
| `accent` | `#52B788` | `#95D5B2` |
| `background` | `#F7FAF7` | `#0A1A0F` |
| `surface` | `#EDF4EE` | `#162B1C` |
| `surfaceElevated` | `#FFFFFF` | `#1F3D27` |
| `textPrimary` | `#0A2318` | `#E8F5EC` |
| `textSecondary` | `#52796F` | `#80B090` |
| `border` | `#C8DFCC` | `#1F4A2C` |
| `destructive` / `success` / `warning` / `info` | `#C62828` / `#1B5E20` / `#F57C00` / `#01579B` | `#EF5350` / `#66BB6A` / `#FFA726` / `#64B5F6` |

## Garnet

A bold, saturated red: confident and gallery-clean rather than warm or earthy (contrast Copper). Light uses `#F5F5F5` background with white cards; dark uses a near-black `#1C1C1C` background with a brightened red.

| Token | Light | Dark |
|---|---|---|
| `primary` (= `accent` = `interactiveFill`) | `#C8102E` | `#E8203E` |
| `secondary` | `#6B6B6B` | `#9B9B9B` |
| `background` | `#F5F5F5` | `#1C1C1C` |
| `surface` | `#FFFFFF` | `#292929` |
| `surfaceElevated` | `#F0F0F0` | `#383838` |
| `textPrimary` | `#2B2B2B` | `#F5F5F5` |
| `textSecondary` | `#6B6B6B` | `#9B9B9B` |
| `textDisabled` | `#A8A8A8` | `#5C5C5C` |
| `border` | `#D4D4D4` | white at 12% opacity |
| `interactiveDisabled` | `#E8E8E8` | `#333333` |
| `destructive` | `#DC2626` | `#FF453A` |
| `success` | `#208228` | `#32D74B` |
| `warning` | `#E66C00` | `#FF9F0A` |
| `info` | `#0F63BE` | `#0A84FF` |

For all presets, `interactiveHover` and `interactivePressed` are `interactiveFill` at 85% and 70% opacity (Garnet: 86% and 72%). `interactiveFill` equals `primary` in every preset except Slate light (`#1E3D7D`).

---

## Choosing a Preset

| If your app is... | Try |
|---|---|
| Professional, data-dense, neutral | `.slate` |
| Creative, expressive, playful | `.aurora` |
| Warm, editorial, grounded | `.copper` |
| Calm, wellness, natural | `.sage` |
| Bold, brand-red, gallery-clean | `.garnet` |

---

## Building a Custom Preset

Copy a preset's theme, change what you need, and wrap the pair in `DFThemePreset(light:dark:)`:

```swift
extension DFThemePreset {
    static let ocean: DFThemePreset = {
        var light = DFTheme.slateLight
        light.colors.primary = .blue
        light.colors.interactiveFill = .blue
        light.radius = DFRadiusTokens(sm: 6, md: 12, lg: 18)

        var dark = DFTheme.slateDark
        dark.colors.primary = .cyan
        dark.colors.interactiveFill = .cyan
        dark.radius = light.radius

        return DFThemePreset(light: light, dark: dark)
    }()
}

struct OceanApp: View {
    var body: some View {
        Text("Ocean").dfThemePreset(.ocean)
    }
}
```

## Per-platform overrides

There is no preset API for per-platform values. Build the theme in code with `#if os(...)` in your own app:

```swift
struct PlatformRoot: View {
    var body: some View {
        var theme = DFTheme.slateLight
        #if os(macOS)
        theme.components.sidebar = DFSidebarTokens(itemCornerRadius: 6)
        #endif
        return Text("Platform").dfTheme(theme)
    }
}
```
