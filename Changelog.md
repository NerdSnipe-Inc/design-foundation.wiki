# Changelog

All notable changes to DesignFoundation are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and the project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

<!-- Nothing yet. -->

---

## [1.7.1]

### Fixed
- **Popups now build on Xcode 16 / Swift 6.0**, the minimum this package documents. 1.7.0 referenced the iOS/macOS 26 SDK's `Glass` type and a struct `nonisolated(unsafe) let`, neither of which the Xcode 16 toolchain accepts, so 1.7.0 did not compile there. The Liquid Glass path is now compiled only with the Xcode 26 SDK, and older toolchains draw `.glass` popups and toasts with the frosted appearance. No API changes. Use 1.7.1 or later; DesignFoundationPro 2.3.0 requires it.

---

## [1.7.0]

This release turns the popup engine into a full surface system: styled popups, a bottom-sheet kind, ready-made popup cards, and styled toasts with titles and actions.

### Added
- **Popup surface styles** — `.dfPopupStyle(_:)` now has `.standard` (upgraded: hairline border, layered soft shadow, continuous corners), `.frosted`, `.glass` (iOS/macOS 26, honors `theme.materials.preferLiquidGlass`), `.accent`, `.gradient`, `.inverse`, `.outlined` and `.tinted(_:)` (per `DFToastSeverity`). Colored styles resolve a foreground that reaches WCAG AA (4.5:1) on every fill stop and re-point the subtree's theme and default `DFButton` at it, so plain content stays legible in every preset, light and dark. See [[Popups]].
- **`DFPopupKind.sheet` / `DFPopupConfiguration.sheet(...)`** — a bottom-anchored, full-width popup with rounded top corners, a grabber and drag-to-dismiss.
- **`DFPopupBackdrop` (`.none` / `.dim` / `.blur`)** via the additive `DFPopupConfiguration.backdrop`. `nil` (default) keeps deriving from `dimsBackground`; a non-nil value wins. `resolvedBackdrop` reports the result.
- **`DFPopupCard`, `DFPopupHeader`, `DFPopupActions`, `DFPopupIconBadge`, `DFPopupAction`** — ready-made popup content with an icon badge or edge-to-edge hero media, a title, a message, up to three actions and an optional close button.
- **Toast styles** — `.dfToast(style:)` and `.dfToastStyle(_:)` gain `.tinted`, `.filled`, `.inverse`, `.frosted`, `.glass` (26+), `.banner` (full-width, flush, severity stripe) and `.compact`; `.default` is upgraded. `DFToastStyle.layout` (default `.floating`) lets a style ask for a flush host.
- **`.dfToast(style:)`** — styles the toast layer directly. Toasts are drawn in an overlay owned by `.dfToast()`, so they read the environment from outside that modifier: `content.dfToastStyle(.tinted).dfToast()` does not restyle them, while `content.dfToast(style: .tinted)` and `content.dfToast().dfToastStyle(.tinted)` do.
- **`DFToastMessage.title` / `actionTitle` / `action`** and matching `DFToastQueue.show(...)` parameters (all optional, existing calls unchanged). Tapping the action runs it, then dismisses the toast. New toasts are announced to VoiceOver.
- **`DFAnimationTokens.spring`** — an additive spring token used for popup entrances; Reduce Motion falls back to a short fade.
- Escape key dismisses popups on macOS.

### Fixed
- **`DFDataTable`** — arrow-key movement from a multi-row selection anchored on `Set.first`, whose order is arbitrary and differs per process, so it could start from a random selected row. It now anchors on the first selected row in table order.

### Changed
- **Documentation** — the docs site has a Popups section with real Simulator recordings; the README, the AI agent context files and `docs/llms.txt` were rewritten against the source; the doc-snippet CI check now also compiles the Swift code in `README.md`; and the notarized DFPlayground download was refreshed with the new Popup Lab. The wiki [[Popups]] and [[Advanced-Popups]] pages were rewritten for the current API.

---

## [1.6.0]

This release adds a themed popup engine and lets toasts appear anywhere on screen.

### Added
- **`.dfPopup(isPresented:)` / `.dfPopup(item:)`** — a themed popup engine with three kinds (`.center`, `.toast`, `.floater`), nine `DFPopupPosition` values, slide/scale/fade/none transitions, auto-dismiss, tap / outside-tap / drag-to-dismiss, and an optional dimmed backdrop. Configured through `DFPopupConfiguration` (with `.toast(...)` and `.floater(...)` presets), restyled through `DFPopupStyle` (`.dfPopupStyle(_:)`), and tunable per theme via `theme.components.popup` (`DFPopupTokens`). `DFPopupHost` is public for embedding the layer in custom containers. See [[Popups]].
- **`DFToastMessage.position` / `DFToastQueue.show(...position:)`** — toasts can appear at any of the nine positions (default `.top`).

### Changed
- **`DFToastQueue` / `.dfToast()`** — now rendered by the popup engine. Source-compatible; toasts additionally support tap-to-dismiss and swipe-to-dismiss toward their edge.

---

## [1.5.0]

This release adds an opt-in lint layer for enforcing token usage in consuming apps and fixes a batch of sidebar, card, badge, and table rendering issues.

### Added
- **`Tooling/swiftlint-design-foundation-tokens.yml`** — a drop-in SwiftLint `custom_rules` block for consuming apps. The compiler can't reject a raw `Color(...)`, `.font(.system(...))`, or hardcoded corner-radius literal in your own views, so this ships as an opt-in lint layer: it flags raw `Color(red:/hue:/white:/hex:)`, named `Color` literals (`.red`, `.gray`, etc.), raw `.font(.system(...))` / `Font.system(...)`, and hardcoded `cornerRadius:` values, all as warnings. The rules are regex-based, so silence legitimate raw values per line rather than disabling a rule project-wide.

### Fixed
- **`DFElevatedCardStyle`** — a fill and shadow alone read as flat on themes where `surface` and `background` are nearly identical (e.g. `.workspace` on macOS). Added a hairline border and raised the shadow from `theme.shadows.sm` to `theme.shadows.md`.
- **`DFFilledBadgeStyle`** — the `.dot` variant and its capsule background hardcoded `theme.colors.destructive`, so every dot badge rendered red regardless of theme. Both now use `theme.colors.primary`.
- **`DFSidebar`** — now applies `.navigationSplitViewColumnWidth(min: 200, ideal: 240, max: 340)`, so a sidebar in a `NavigationSplitView` column no longer falls back to the system's narrow default width. It remains user-resizable.
- **`DFSidebarStyle`** (`.standard`, `.plain`, `.glass`) — item labels are limited to one line and truncate instead of wrapping and distorting row height.
- **`DFDataTable`** — static-column tables on macOS (6 columns or fewer) showed two stacked header rows because the native `Table` header was drawn alongside the custom one. The native header is now hidden.

### Changed
- **Documentation** — the docs site now covers the primitives added in 1.3.0 and 1.4.0 and lists the Garnet preset on the theme presets page. The AI agent context files (`CLAUDE.md`, `AGENTS.md`, `.cursor/rules/design-foundation.mdc`) gained a section on the token lint rules.

---

## [1.4.0]

This release adds a family of content and article primitives, a bottom container, a radio picker, and an image gallery.

### Added
- **`DFArticleRow`, `DFAuthorView`, `DFRelativeTimeTag`, `DFInlineTagView`, `DFMetadataRow`** — content-row primitives for feeds, news, and docs lists: title, author, relative time, and tags, composable standalone or together. `DFRelativeTimeTag` formats via `RelativeDateTimeFormatter`; `DFInlineTagView` is a decorative pill distinct from `DFChip` (no selection or dismiss state).
- **`DFBottomContainer` / `.dfBottomBar { }`** — pins content such as a checkout total or a "Continue" button to the bottom of a view on a themed surface.
- **`DFRadioPickerView`** — single-select inline list of labeled radio rows, distinct from `DFPicker`'s menu/wheel presentation.
- **`DFImageGallery` / `.dfImageGallery(isPresented:images:)`** — full-screen swipeable image viewer with a page indicator.
- **`DFComponentTokens`** — two new per-component override structs: `DFArticleRowTokens` and `DFBottomContainerTokens`.
- **Screenshot catalog** — `Content/index.md` and `scripts/generate_screenshot_catalog.py` produce framed screenshots (117 in `Content/Frames`) of the playground screens and galleries. Regenerate with `python3 scripts/generate_screenshot_catalog.py`.

---

## [1.3.3]

### Fixed
- Optimized the repository's logo image (~405 KB to ~186 KB). No public API changes.

---

## [1.3.2]

### Fixed
- **Package failed to resolve on a fresh checkout** — the `DocSnippetCheck` target pointed at `scripts/DocSnippetCheck/Generated`, a directory that was never committed, which broke `swift package resolve` and `swift build` on case-sensitive file systems. All references (`Package.swift`, `.gitignore`, `scripts/check_doc_snippets.py`, the doc-snippets workflow) now use the lowercase `scripts/` directory, and a tracked `Placeholder.swift` keeps it non-empty. No public API changes.

---

## [1.3.1]

### Added
- **`DFBrandedButtonStyle`** — `DFButton`'s internal `ButtonStyle` bridge is now public, so any native `Button` can be branded with `.buttonStyle(.df(_:role:))` while keeping its real content (icons via `Label`, custom layouts).

### Fixed
- **`DFCard` blocking scroll** — `DFCard` attached `.onTapGesture` and a zero-distance `DragGesture` even when no `action` was provided, which could win against a parent `ScrollView`'s drag recognizer and block scrolling. Both gestures are now attached only when `action != nil`.

---

## [1.3.0]

This release adds a large set of content and commerce primitives, wires material tokens into the theme, and expands per-component token overrides.

### Added
- **`DFCalendarView`** — themed month-grid calendar with a `selection: Binding<Date>`, optional external `displayedMonth`, `minimumDate` / `maximumDate` bounds, and a `dayContent` slot for event dots and badges. Respects the environment calendar and locale, with no hardcoded first weekday.
- **`DFEmptyState`** — icon, title, optional message, and optional action button. New optional `secondaryActionTitle` / `onSecondaryAction` parameters render a second, ghost-styled button for two-choice screens such as "Allow" / "Not Now".
- **`DFCommandPalette`** — Cmd-K-style overlay via `.dfCommandPalette(isPresented:items:placeholder:onSelect:)` with case-insensitive filtering on title and subtitle, and macOS keyboard navigation (up/down to highlight, Return to select, Escape to dismiss).
- **`DFChip`** — themed chip with `.label`, `.labelWithIcon`, `.dismissible(onDismiss:)`, and `.selectable` variants (selection state is the separate `isSelected:` parameter), and `.filled` (default), `.tinted`, and `.outlined` styles.
- **`DFRatingView`** — `.stars` (default, half-star support) and `.numeric` styles, in `.readOnly` and `.interactive(onChange:)` modes; the interactive mode exposes a VoiceOver adjustable action.
- **`DFPriceView` / `DFPriceSummaryView`** — currency-formatted price display with an optional strikethrough `compareAtAmount`, and a line-item order summary built from `DFPriceLineItem`s with a `.total` emphasis row.
- **`DFEntityRow` / `DFEntityCard`** — "media + title/subtitle + trailing" summary row and its grid/card sibling, distinct from `DFListRow`.
- **`DFGrid` / `DFCarousel`** — themed `LazyVGrid` wrapper (`.fixed(Int)` or `.adaptive(minWidth:)` columns) and horizontal-scroll wrapper.
- **`DFQuantityStepper`** — themed quantity stepper with `.bordered` (default) and `.compact` styles, VoiceOver-adjustable.
- **`DFBanner`** — full-width, persistent, inline banner reusing `DFToastSeverity`, with an optional action button and optional user dismissal. It is placed directly in the view hierarchy and is not built on `DFToastQueue`.
- **`DFMaterialTokens` wired into the theme** — `DFTheme.materials` is now a real property, and all 16 `.glass` styles read `surfaceMaterial` / `elevatedMaterial` from it. Setting `theme.materials.preferLiquidGlass = false` makes every `.glass` style fall back to its non-glass appearance. `DFMaterialTokens` no longer carries an `@available` gate; only the individual `.glass` styles remain iOS/macOS 26+.
- **`DFComponentTokens`** — seven new per-component override structs: `DFDividerTokens`, `DFProgressBarTokens`, `DFSkeletonTokens`, `DFToggleTokens`, `DFDatePickerTokens`, `DFSidebarTokens`, `DFTabBarTokens`. Slider, Picker, and NavigationBar have none, as they are thin native-control wrappers.

### Fixed
- **Swift 6 strict-concurrency build failure** — `DFProgressBarStyle`, `DFSecureFieldStyle`, `DFSliderStyle`, `DFToggleStyle`, `DFSidebarStyle`, and `DFDatePickerStyle` failed a clean `swift build` on newer toolchains. Each protocol's view-building requirement is now `@MainActor`.

### Changed
- **AI agent context files** — `CLAUDE.md`, `AGENTS.md`, and `.cursor/rules/design-foundation.mdc` gained reference sections for the new components.

---

## [1.2.0]

This release adds a fifth theme preset, a `style:` convenience on `DFButton`, and a CI gate that compiles the documentation's code samples.

### Added
- **`DFButton` `style:` init parameter** — `DFButton("Open", style: .outlined) { }` as an alternative to the `.dfButtonStyle()` modifier. Purely additive.
- **`.garnet` theme preset** — a bold, saturated red preset: `DFThemePreset.garnet`, `DFTheme.garnetLight`, `DFTheme.garnetDark`.
- **Doc-snippet CI gate** — every `swift` code sample in `CLAUDE.md`, `AGENTS.md`, and the Cursor rule is compiled against the package on every PR (`scripts/check_doc_snippets.py`, `.github/workflows/doc-snippets.yml`), so a sample that no longer matches the API fails CI.

### Changed
- **AI agent context files and docs site** — the component reference in `CLAUDE.md`, `AGENTS.md`, and the Cursor rule was checked against the source and corrected to match the real API.

---

## [1.1.2]

This patch rounds out the text input story with a proper multiline field, fills a gap in the type scale, and ships a handful of navigation and accessibility improvements that had been accumulating.

### Added
- **`DFTextArea`** — multiline text input styled to match `DFTextField` end-to-end: same label, placeholder, focus border, validation state, and disabled appearance. `minLines` / `maxLines` bounds the visible height and the editor scrolls when content overflows. Closes the last gap in the forms input set.
- **`DFTextScale.labelLarge`** — new scale step between `.headline` and `.label`, rendered as `.callout` semibold. Use it for card section headers, list item titles, and any spot where `.headline` feels too heavy but `.label` doesn't carry enough weight.
- **`DFNavigationBar` leading + trailing overload** — modifier now accepts both a leading and a trailing content builder in a single call.
- **`DFTabItem.badge`** — supports `.count(Int)` and `.dot` variants for surfacing unread counts and presence indicators on tab items.
- **`DFSidebarItem.badge`** — supports `.count(Int)`, `.dot`, and `.text(String)` variants.
- **`DFTooltip` `placement` parameter** — accepts a `DFTooltipPlacement` value (`.top`, `.bottom`, `.leading`, `.trailing`) to control which side the bubble extends from.

### Changed
- **`DFTypographyTokens`** — `labelLarge` token added with a matching default value so the new scale step is available wherever token access is used.
- **CLAUDE.md component reference** — `DFTextArea` added to the Text Fields section with its full call-site signature and available parameters.

### Fixed
- **`DFCard`** — press animation now suppresses correctly when `accessibilityReduceMotion` is enabled.
- **`DFProgressBar`** — `.circular` style centers properly in `HStack` layouts.
- **`DFSkeleton`** — shimmer gradient no longer produces visual artifacts on ProMotion displays at 120 Hz.

---

## [1.1.1]

This release ships the forms and data grid systems, closes the gap on table selection, and adds comprehensive AI agent context files so large-language-model tools can generate idiomatic DesignFoundation code without extra prompting.

### Added

**Data Components**
- `DFDataTable` — sortable, selectable table with single and multi-row selection modes and macOS keyboard navigation
- `DFDataGrid` — editable, paginated, sortable grid with `DFDataGridColumn` (including `validator` and `editor` builders) and `DFDataGridLargeDatasetStrategy` (`.pagination(pageSize:)` / `.virtualScrolling` / `.none`)
- `DFDataGridDataSource` protocol for async data loading

**Forms and Validation**
- `DFFormState` — `@Observable` multi-field form coordinator with `register(fieldId:validators:)`, `binding(for:)`, `state(for:)`, `validate()`, `touchAll()`, `reset()`, and `isValid`
- `DFValidatedTextField` — convenience wrapper connecting a field to a `DFFormState` registration
- `DFFieldValidator` protocol — composable, `Sendable` validation building block
- Built-in validators: `DFRequiredValidator`, `DFEmailValidator`, `DFMinLengthValidator`, `DFMaxLengthValidator`, `DFRegexValidator`

**AI Agent Guidance**
- `CLAUDE.md` — component reference and behavioral rules for Claude Code and other AI agents operating in projects that depend on DesignFoundation
- `AGENTS.md` — equivalent guidance for OpenAI Codex and compatible runtimes

### Fixed
- `DFSecureField` reveal toggle not respecting `isEnabled` environment value
- `DFPicker` `.segmented` style not applying `theme.colors.primary` tint on macOS 15
- `DFFormState` `validate()` not running validators for fields with empty initial values

---

## [1.0.3]

### Added
- Semantic text styles on `DFText`: `.display`, `.title`, `.headline`, `.body`, `.label`, `.caption`
- `DFTextStyle` now exposes `.lineSpacing` and `.tracking` in addition to `.font`
- `DFTypographyTokens` constructor accepts custom `DFTextStyle` values per scale level
- `.dfTextStyle(_:)` cascade modifier — apply to a container to style all child `DFText` instances

### Fixed
- `theme.colors.surfaceElevated` resolving to wrong adaptive color on macOS 15 in dark mode
- `DFDivider` `.labeled` style label text truncating on narrow layouts
- `DFSkeleton` gradient bounds calculation off-by-one on non-3x displays

---

## [1.0.0]

Initial public release.

### Added
- `DFTheme` — central theme value type with seven token namespaces
- `DFThemePreset` — paired light/dark `DFTheme` with `.dfThemePreset(_:)` modifier
- `DFColorTokens` (19 semantic color properties)
- `DFSpacingTokens` (xs / sm / md / lg / xl / xxl)
- `DFRadiusTokens` (none / sm / md / lg / full)
- `DFTypographyTokens` (display / title / headline / body / label / caption)
- `DFAnimationTokens` (fast / default / slow)
- `DFShadowTokens` (none / sm / md / lg)
- `DFComponentTokens` with per-component overrides for button, text field, card, avatar, badge, icon
- Four built-in presets: `.slate`, `.aurora`, `.copper`, `.sage`
- `DFPlatformContext` and `DFPlatformVariant` for internal cross-platform adaptation
- **Buttons:** `DFButton` — `.filled`, `.outlined`, `.ghost`, `.tinted`, `.glass`; `DFButtonRole`; `DFButtonStyle` protocol
- **Inputs:** `DFTextField`, `DFSecureField`, `DFToggle`, `DFSlider`, `DFPicker`, `DFDatePicker`, `DFCheckbox` — each with style protocols and `.glass` variants
- **Validation:** `DFValidationState` enum
- **Layout:** `DFCard` — `.elevated`, `.outlined`, `.filled`, `.glass`; `DFCardStyle` protocol
- **Primitives:** `DFBadge`, `DFAvatar`, `DFIcon`, `DFText`, `DFDivider` — each with style protocols
- **Lists:** `DFList`, `DFListRow` with accessories (`.navigation`, `.checkmark`, `.toggle`, `.badge`, `.custom`)
- **Tables:** `DFTable` with `DFTableColumn`, sort support, and `DFColumnWidth`
- **Loading:** `DFProgressBar`, `DFSkeleton`
- **Navigation:** `DFSidebar`, `DFTabBar`, `dfNavigationBar` modifier — all cross-platform, no `#if os()` required
- **Overlays:** `DFModal`, `DFSheet`, `DFPopover`, `DFTooltip`
- **Feedback:** `DFAlert`, `DFAlertAction`, `DFAlertActionRole`; `DFToast`, `DFToastQueue`, `DFToastMessage`, `DFToastSeverity`
- Swift 6 strict concurrency — all public types conform to `Sendable`

---

## [0.6.0]

Beta milestone: navigation components stabilized.

### Added
- `DFSidebar` with `DFSidebarItem`, `DFSidebarSection`, and three style variants
- `DFTabBar` with `DFTabItem` and three style variants
- `dfNavigationBar` view modifier with display modes and style variants
- `DFPlatformContext` injected alongside `DFTheme` by `.dfTheme(_:)`

### Fixed
- `DFModal` not presenting on macOS when called from a toolbar button
- `DFSheet` detent `.medium` overshooting target height on devices with notch

---

## [0.5.0]

Beta milestone: overlay and feedback components added.

### Added
- `DFModal`, `DFSheet`, `DFPopover`, `DFTooltip`
- `DFAlert` with `DFAlertConfiguration`, `DFAlertAction`, `DFAlertActionRole`
- `DFToast`, `DFToastQueue`, `DFToastMessage`, `DFToastSeverity`

---

## [0.4.0]

Beta milestone: list and data-display components added.

### Added
- `DFList` with optional delete and reorder support
- `DFListRow` with all accessory types
- `DFTable` and `DFTableColumn`
- `DFProgressBar` with linear and circular styles
- `DFSkeleton` with four shape variants and shimmer animation

---

## [0.3.0]

Beta milestone: primitive components added.

### Added
- `DFBadge` — numeric, text, and dot variants with four styles
- `DFAvatar` — initials fallback, URL image, presence badge
- `DFIcon` — SF Symbol and custom image with five sizes
- `DFText` — six semantic text styles
- `DFDivider` — horizontal, vertical, and labeled variants

---

## [0.2.0]

Beta milestone: layout component and all input controls added.

### Added
- `DFCard` with press animation and four style variants
- `DFTextField`, `DFSecureField`, `DFValidationState`
- `DFToggle`, `DFSlider`, `DFPicker`, `DFDatePicker`, `DFCheckbox`

---

## [0.1.0]

Alpha release: theming system and `DFButton`.

### Added
- `DFTheme`, `DFThemePreset`, `.dfTheme(_:)`, `.dfThemePreset(_:)`
- All seven token namespaces
- `.slate`, `.aurora`, `.copper`, `.sage` presets
- `DFButton` with `.filled`, `.outlined`, `.ghost` styles

---

*For migration guides between major versions, see the [Releases page](https://github.com/NerdSnipe-Inc/design-foundation/releases).*
