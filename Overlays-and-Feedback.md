# Overlays and Feedback

DesignFoundation ships seven presentation modifiers built on native SwiftUI presentation, plus a themed popup engine and an alert and toast layer:

| Modifier | What it presents | Built on |
|---|---|---|
| `.dfModal(isPresented:onDismiss:content:)` | Dialog-style modal | SwiftUI `.sheet` |
| `.dfFullscreenModal(isPresented:onDismiss:content:)` | Full-screen modal | `.fullScreenCover` on iOS/visionOS, `.sheet` on macOS |
| `.dfSheet(isPresented:onDismiss:content:)` | Bottom sheet with detents | SwiftUI `.sheet` |
| `.dfPopover(isPresented:attachmentAnchor:arrowEdge:content:)` | Anchored popover | SwiftUI `.popover` |
| `.dfTooltip(_:delay:placement:)` | Hint bubble | Long-press overlay on iOS/visionOS, `.help` on macOS |
| `.dfCommandPalette(isPresented:items:placeholder:onSelect:)` | Searchable command palette | Overlay |
| `.dfImageGallery(isPresented:images:initialIndex:)` | Swipeable full-screen image viewer | `.fullScreenCover` on iOS/visionOS, `.sheet` on macOS |

None of these is a constructible view: each is a `View` modifier. There is no `DFModal(isPresented:)`, `DFSheet(...)`, `DFPopover(...)` or `DFTooltip(...)` initializer. Alerts and toasts are covered in [[Alerts-and-Toasts]]; the free popup engine (`.dfPopup`) is covered in [[Popups]] and its Pro extensions in [[Advanced-Popups]].

All of them read the active `DFTheme` and a style from the environment. Each overlay has its own style protocol (`DFModalStyle`, `DFSheetStyle`, `DFPopoverStyle`, `DFTooltipStyle`, `DFCommandPaletteStyle`) and a matching `.dfXStyle(_:)` modifier. See [[Style-System]] for the shared pattern.

**Related pages:** [[Getting-Started]] · [[Theming]] · [[Buttons]] · [[Liquid-Glass]]

---

## Choosing an overlay

| Need | Use |
|---|---|
| Blocking task flow or form | `.dfModal` or `.dfFullscreenModal` |
| Short list of choices, filters, secondary detail | `.dfSheet` (use `DFCompactSheetStyle` for medium-only) |
| Contextual panel next to a control | `.dfPopover` |
| Label for an icon-only control | `.dfTooltip` |
| Cmd-K style jump-to-command | `.dfCommandPalette` |
| Photo viewer | `.dfImageGallery` |
| Yes/no confirmation | `.dfAlert` ([[Alerts-and-Toasts]]) |
| Transient status | `DFToastQueue` ([[Alerts-and-Toasts]]) |
| Themed card, floater, banner or custom bottom sheet | `.dfPopup` ([[Popups]]) |

---

## Modal

`.dfModal` presents content in a native sheet whose content is wrapped by the active `DFModalStyle`. `.dfFullscreenModal` has the same parameters and covers the whole screen on iOS and visionOS; on macOS it falls back to a sheet. Both take an optional `onDismiss` closure. There is no item-binding overload.

```swift
struct ModalExample: View {
    @State private var showModal = false
    @State private var showFullscreen = false

    var body: some View {
        VStack {
            DFButton("Open modal") { showModal = true }
            DFButton("Open fullscreen", style: .outlined) { showFullscreen = true }
        }
        .dfModal(isPresented: $showModal, onDismiss: { }) {
            VStack(spacing: 12) {
                DFText("Edit profile", scale: .headline)
                DFButton("Done") { showModal = false }
            }
            .padding()
        }
        .dfFullscreenModal(isPresented: $showFullscreen) {
            DFButton("Close") { showFullscreen = false }
        }
    }
}
```

### Modal styles

`DFModalStyle` has one convenience shorthand and one further built-in.

| Style | Access | Look |
|---|---|---|
| `DFStandardModalStyle` | `.standard` (default) | Content fills the modal on the theme `background` color, ignoring the safe area |
| `DFGlassModalStyle` | `DFGlassModalStyle()` (no `.glass` shorthand exists; `@available(iOS 26, macOS 26, *)`) | `.regularMaterial` background |

```swift
@available(iOS 26, macOS 26, *)
struct GlassModalExample: View {
    @State private var show = false

    var body: some View {
        DFButton("Open") { show = true }
            .dfModal(isPresented: $show) { Text("Glass modal").padding() }
            .dfModalStyle(DFGlassModalStyle())
    }
}
```

The presenting modifier reads the style from the environment *outside* itself, so apply `.dfModalStyle(_:)` after (outside) `.dfModal`, as above. The same rule holds for every style modifier on this page: `.dfSheetStyle`, `.dfPopoverStyle`, `.dfTooltipStyle` and `.dfCommandPaletteStyle` go after the modifier they style.

---

## Sheet

`.dfSheet(isPresented:onDismiss:content:)` presents a native sheet; the style supplies detents and background. The environment style is `DFSheetStyle`.

| Style | Access | Detents | Background |
|---|---|---|---|
| `DFStandardSheetStyle` | `.standard` (default) | `.medium`, `.large` | theme `background` |
| `DFCompactSheetStyle` | `.compact` | `.medium` only | theme `background` |
| `DFGlassSheetStyle` | `.glass` (iOS/macOS 26+) | `.medium`, `.large` | `theme.materials.surfaceMaterial` when `preferLiquidGlass` is true, otherwise the theme `background` |

```swift
struct SheetExample: View {
    @State private var showFilters = false

    var body: some View {
        DFButton("Filters") { showFilters = true }
            .dfSheet(isPresented: $showFilters, onDismiss: { }) {
                VStack(alignment: .leading, spacing: 12) {
                    DFText("Filters", scale: .headline)
                    DFToggle("In stock only", isOn: .constant(true))
                }
                .padding()
            }
            .dfSheetStyle(.compact)
    }
}
```

Styles only shape the sheet content and its `presentationDetents` / `presentationBackground`; a custom detent (for example a fixed height) means writing your own `DFSheetStyle`.

---

## Popover

`.dfPopover(isPresented:attachmentAnchor:arrowEdge:content:)` forwards `attachmentAnchor` (default `.rect(.bounds)`) and `arrowEdge` (default `.top`) to SwiftUI's `.popover`, and wraps the content in the active `DFPopoverStyle`.

| Style | Access | Look |
|---|---|---|
| `DFArrowPopoverStyle` | `.arrow` (default) | `theme.spacing.md` padding, `minWidth: 180`, `surface` background |
| `DFCompactPopoverStyle` | `.compact` | `theme.spacing.sm` padding, `surface` background |
| `DFGlassPopoverStyle` | `.glass` (iOS/macOS 26+) | Like arrow, with `elevatedMaterial` and a hairline rim when `theme.materials.preferLiquidGlass` is true |

```swift
struct PopoverExample: View {
    @State private var showInfo = false

    var body: some View {
        Button("Info") { showInfo = true }
            .dfPopover(isPresented: $showInfo, arrowEdge: .bottom) {
                Text("Popover content")
            }
            .dfPopoverStyle(.compact)
    }
}
```

---

## Tooltip

`.dfTooltip(_ text: String, delay: Double = 0.5, placement: DFTooltipPlacement = .top)`.

- **macOS:** uses the system `.help(text)`. `delay` and `placement` are ignored and the style is not used.
- **iOS and visionOS:** a long press of `delay` seconds shows the tooltip bubble; it hides after two seconds or on the next tap.

`DFTooltipPlacement` cases: `.top`, `.bottom`, `.leading`, `.trailing`. Styles: `DFBubbleTooltipStyle` (`.bubble`, default) and `DFGlassTooltipStyle` (`.glass`, iOS/macOS 26+, `elevatedMaterial` when `preferLiquidGlass`, else `surfaceElevated`). Apply `.dfTooltipStyle(_:)` after (outside) `.dfTooltip`.

```swift
struct TooltipExample: View {
    var body: some View {
        Button { } label: { Image(systemName: "gearshape") }
            .dfTooltip("Settings", delay: 0.4, placement: .bottom)
            .dfTooltipStyle(.bubble)
    }
}
```

---

## Command palette

`.dfCommandPalette(isPresented:items:placeholder:onSelect:)` floats a themed search field and a filtered results list over the current content. The palette's contents are fixed; you supply the items and one selection callback.

- `DFCommandPaletteItem(id:title:subtitle:icon:)` is a plain `Sendable`, `Equatable` value. `id` defaults to a new UUID string, `subtitle` and `icon` (an SF Symbol name) are optional. There is no per-item action closure.
- Filtering is `DFCommandPaletteFilter.filter(items:query:)`: a case-insensitive substring match on `title` and `subtitle`; an empty or whitespace-only query returns everything in input order. The function is public if you want to reuse it.
- `placeholder` defaults to `"Search…"`.
- Keyboard: up and down arrow move the highlight, Return selects, Escape dismisses. Tapping outside dismisses. `onSelect` runs immediately before the palette closes.
- One style ships: `DFStandardCommandPaletteStyle` (`.standard`; elevated panel, `radius.lg` corners, border, large shadow, max width 560). Restyle with `.dfCommandPaletteStyle(_:)`.

```swift
struct PaletteExample: View {
    @State private var showPalette = false
    let commands = [
        DFCommandPaletteItem(id: "new", title: "New Document", icon: "doc.badge.plus"),
        DFCommandPaletteItem(id: "settings", title: "Settings", subtitle: "Preferences", icon: "gear"),
    ]

    var body: some View {
        DFButton("Open palette") { showPalette = true }
            .dfCommandPalette(isPresented: $showPalette, items: commands, placeholder: "Type a command") { item in
                print(item.id)
            }
            .dfCommandPaletteStyle(.standard)
    }
}
```

---

## Image gallery

`.dfImageGallery(isPresented:images:initialIndex:)` takes `[Image]` and an `initialIndex` (default `0`). It covers the screen on iOS and visionOS and is a sheet on macOS. Pages swipe in a `TabView`; on iOS the page indicator is always shown, and a close button (accessibility label "Close") is drawn top trailing. The background is the theme `background`. There is no style protocol.

```swift
struct GalleryExample: View {
    @State private var showGallery = false
    let photos = [Image(systemName: "photo"), Image(systemName: "photo.fill")]

    var body: some View {
        DFButton("View photos") { showGallery = true }
            .dfImageGallery(isPresented: $showGallery, images: photos, initialIndex: 1)
    }
}
```

---

## Glass availability

The `.glass` shorthands on `DFSheetStyle`, `DFPopoverStyle` and `DFTooltipStyle`, and the `DFGlassModalStyle` type, are `@available(iOS 26, macOS 26, *)`. Wrap uses in `if #available(iOS 26, macOS 26, *)` or an `@available` declaration when your deployment target is lower. When `theme.materials.preferLiquidGlass` is false, the glass sheet, popover and tooltip fall back to their non-material color tokens. The glass popup and toast styles are documented in [[Popups]] and [[Alerts-and-Toasts]].

## Accessibility

- Modals, sheets, popovers, the full-screen modal and the gallery use native SwiftUI presentation, so focus handling and dismissal gestures are the system's.
- The gallery close button is labeled "Close".
- The command palette is keyboard driven (arrows, Return, Escape).
- On macOS the tooltip is the system help tag, so it is exposed as help text.
