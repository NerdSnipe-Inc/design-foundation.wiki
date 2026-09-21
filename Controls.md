# Controls

Reference for DesignFoundation's interactive controls: **DFToggle**, **DFSlider**, **DFCheckbox**, **DFPicker**, **DFDatePicker**, **DFQuantityStepper**, **DFRadioPickerView** and **DFCalendarView**. Text entry (`DFTextField`, `DFSecureField`, `DFTextArea`) is on [[Text-Fields-and-Inputs]]; keyed form state and validators are on [[Forms-and-Validation]]. Docs-site overview: [Inputs](https://nerdsnipe-inc.github.io/design-foundation/#inputs).

Every control reads the active `DFTheme` from `@Environment(\.dfTheme)` and respects `.disabled(_:)`. Where a control has a style protocol, the style is set with a `.df…Style(_:)` modifier that flows down the environment, so one modifier on a container styles every matching control inside it.

---

## Choosing a control

| Scenario | Use |
|---|---|
| Turn a setting on or off with immediate effect | `DFToggle` (default `.switch` style) |
| Binary agreement collected before a form is submitted | `DFCheckbox` (or `DFToggle` with `.checkbox` style) |
| 2–4 options visible at once | `DFPicker` with `.segmented` |
| One option from a longer list, in a menu | `DFPicker` (default `.menu`) |
| One option from a short inline list of labeled rows | `DFRadioPickerView` |
| A value along a range | `DFSlider` |
| A whole-number quantity with +/- buttons | `DFQuantityStepper` |
| A date or time | `DFDatePicker` |
| A month grid with selectable days | `DFCalendarView` |

---

## DFToggle

```text
DFToggle(_ label: String, isOn: Binding<Bool>)
```

The label is required. VoiceOver reads the label and announces "On" / "Off".

```swift
struct ToggleExamples: View {
    @State private var notifications = true
    @State private var remember = false
    @State private var autoSave = true

    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            DFToggle("Enable notifications", isOn: $notifications)
            DFToggle("Remember this device", isOn: $remember).dfToggleStyle(.checkbox)
            DFToggle("Auto-save", isOn: $autoSave).disabled(!notifications)
        }
    }
}
```

### Styles (`.dfToggleStyle(_:)`, `\.dfToggleStyle`)

| Shorthand | Type | Availability | Look |
|---|---|---|---|
| `.switch` (default) | `DFSwitchToggleStyle` | all | Native `Toggle` with `.toggleStyle(.switch)`, tinted `theme.colors.primary` |
| `.checkbox` | `DFCheckboxToggleStyle` | all | Rounded-square check box, 20 pt by default |
| `.glass` | `DFGlassToggleStyle` | iOS 26+ / macOS 26+ | Checkbox-shaped rendering (22 pt box) with a glass material behind it; it is not a switch |

`theme.components.toggle` is a `DFToggleTokens` with one field, `checkboxSize: CGFloat?` (`nil` means 20), read by the checkbox style.

```swift
struct LargeCheckboxToggle: View {
    @State private var agreed = false

    var body: some View {
        var theme = DFTheme.slateLight
        theme.components.toggle = DFToggleTokens(checkboxSize: 28)
        return DFToggle("I agree", isOn: $agreed)
            .dfToggleStyle(.checkbox)
            .dfTheme(theme)
    }
}
```

A custom style conforms to `DFToggleStyle` and `Sendable`. `DFToggleStyleConfiguration` has `label`, `isOn` (a `Binding<Bool>`), `isDisabled` and `theme`.

```swift
struct PillToggleStyle: DFToggleStyle, Sendable {
    func makeBody(configuration: DFToggleStyleConfiguration) -> some View {
        let theme = configuration.theme
        Button {
            configuration.isOn.wrappedValue.toggle()
        } label: {
            Text(configuration.label)
                .padding(.horizontal, theme.spacing.md)
                .padding(.vertical, theme.spacing.sm)
                .background(
                    Capsule().fill(configuration.isOn.wrappedValue ? theme.colors.primary : theme.colors.surface)
                )
        }
        .buttonStyle(.plain)
        .disabled(configuration.isDisabled)
    }
}
```

---

## DFSlider

```text
DFSlider(_ label: String? = nil, value: Binding<Double>, in range: ClosedRange<Double> = 0...1, step: Double? = nil)
```

`step: nil` gives a continuous slider. The accessibility label is `label`, or "Slider" when there is none; the accessibility value is the current value formatted with `%.0f`.

```swift
struct SliderExamples: View {
    @State private var volume = 0.5
    @State private var fontSize = 16.0
    @State private var quality = 2.0

    var body: some View {
        VStack(spacing: 20) {
            DFSlider("Volume", value: $volume)
            DFSlider("Font size", value: $fontSize, in: 10...32)
                .dfSliderStyle(.labeled)
            DFSlider("Quality", value: $quality, in: 1...5, step: 1)
        }
    }
}
```

Styles (`.dfSliderStyle(_:)`): `.standard` (default, `DFStandardSliderStyle`: optional caption label above a native slider), `.labeled` (`DFLabeledSliderStyle`: label on the left, current value on the right, and min / max under the track) and `.glass` (`DFGlassSliderStyle`, iOS 26+ / macOS 26+). The labeled style prints values with `%.0f`, so it shows whole numbers only — a `0...1` range displays as `0` and `1`. There is no `DFSliderTokens` struct.

---

## DFCheckbox

```text
DFCheckbox(isChecked: Binding<Bool>, label: String = "")
```

The label is a keyword argument (not positional) and defaults to empty. The whole row is a plain button; tapping toggles the binding. VoiceOver value is "checked" / "unchecked", and the label falls back to "Checkbox" when empty.

```swift
struct CheckboxExamples: View {
    @State private var terms = false
    @State private var newsletter = true
    @State private var interests: Set<String> = ["Design"]

    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            DFCheckbox(isChecked: $terms, label: "I agree to the terms")
            DFCheckbox(isChecked: $newsletter, label: "Send me the newsletter")

            // Multi-select: bridge a Set to one Bool binding per option
            ForEach(["Design", "Code", "Music"], id: \.self) { topic in
                DFCheckbox(
                    isChecked: Binding(
                        get: { interests.contains(topic) },
                        set: { isOn in
                            if isOn { interests.insert(topic) } else { interests.remove(topic) }
                        }
                    ),
                    label: topic
                )
            }
        }
    }
}
```

Style protocol `DFCheckboxStyle` (`.dfCheckboxStyle(_:)`) ships one built-in, `.default` (`DFDefaultCheckboxStyle`: 20 pt rounded box, `theme.colors.primary` when checked, white checkmark). `DFCheckboxStyleConfiguration` has `isChecked`, `isEnabled` and `theme`. `DFCheckbox` is the component in `Supplementary/Checkbox`; the other way to get a checkbox look is `DFToggle(...).dfToggleStyle(.checkbox)`.

---

## DFPicker

```text
DFPicker<SelectionValue: Hashable & Sendable, Content: View>(
    _ label: String, selection: Binding<SelectionValue>, @ViewBuilder content: () -> Content)
```

The content is a `@ViewBuilder` of tagged views (there is no `options:` array). It wraps a native `Picker`, so tag each row.

```swift
struct RolePickerExample: View {
    enum Role: String, CaseIterable, Identifiable, Hashable, Sendable {
        case admin = "Admin", editor = "Editor", viewer = "Viewer"
        var id: String { rawValue }
    }

    @State private var role: Role = .editor

    var body: some View {
        VStack(spacing: 16) {
            DFPicker("Role", selection: $role) {
                ForEach(Role.allCases) { role in
                    Text(role.rawValue).tag(role)
                }
            }

            DFPicker("Role", selection: $role) {
                ForEach(Role.allCases) { role in
                    Text(role.rawValue).tag(role)
                }
            }
            .dfPickerStyle(.segmented)
        }
    }
}
```

Styles (`.dfPickerStyle(_:)`):

| Shorthand | Type | Notes |
|---|---|---|
| `.menu` (default) | `DFMenuPickerStyle` | Native menu picker, tinted `theme.colors.primary` |
| `.segmented` | `DFSegmentedPickerStyle` | Native segmented control |
| `.wheel` | `DFWheelPickerStyle` | Wheel on iOS (and watchOS); on other platforms (macOS, visionOS) it renders as a menu (`#if os(iOS) || os(watchOS)` in `DFPickerStyle.swift`) |
| `.glass` | `DFGlassPickerStyle` | iOS 26+ / macOS 26+ |

`DFPickerStyleConfiguration` has `label`, `content` (`AnyView`), `isDisabled` and `theme`. There is no `DFPickerTokens` struct.

---

## DFDatePicker

```text
DFDatePicker(_ label: String, selection: Binding<Date>,
             in dateRange: ClosedRange<Date>? = nil,
             displayedComponents: DatePickerComponents = [.date])
```

`displayedComponents` defaults to `[.date]`; pass `[.date, .hourAndMinute]` for date and time.

```swift
struct DatePickerExamples: View {
    @State private var birthday = Date()
    @State private var meeting = Date()

    var body: some View {
        VStack(spacing: 16) {
            DFDatePicker("Birthday", selection: $birthday, in: Date.distantPast...Date())
            DFDatePicker("Meeting", selection: $meeting, displayedComponents: [.date, .hourAndMinute])
                .dfDatePickerStyle(.graphical)
        }
    }
}
```

Styles (`.dfDatePickerStyle(_:)`): `.compact` (default, `DFCompactDatePickerStyle`), `.graphical` (`DFGraphicalDatePickerStyle`, month grid), `.wheel` (`DFWheelDatePickerStyle`, wheel on iOS and visionOS, falls back to graphical on macOS) and `.glass` (`DFGlassDatePickerStyle`, iOS 26+ / macOS 26+). The compact, graphical and wheel styles read `theme.components.datePicker` (`DFDatePickerTokens`: optional `horizontalPadding`, `verticalPadding`; `nil` inherits `theme.spacing.md` and `.sm`).

---

## DFQuantityStepper

A +/- control for whole numbers (named to avoid clashing with SwiftUI's `Stepper`).

```text
DFQuantityStepper(value: Binding<Int>, range: ClosedRange<Int> = 0...99, step: Int = 1)
```

The buttons clamp to `range`. VoiceOver exposes it as one adjustable element labeled "Quantity" with the current value.

```swift
struct StepperExamples: View {
    @State private var quantity = 1
    @State private var guests = 2

    var body: some View {
        VStack(spacing: 16) {
            DFQuantityStepper(value: $quantity, range: 1...10)
            DFQuantityStepper(value: $guests, range: 0...20, step: 2)
                .dfQuantityStepperStyle(.compact)
        }
    }
}
```

Styles: `.bordered` (default, `DFBorderedQuantityStepperStyle`: pill with the number between the buttons, 28 pt buttons) and `.compact` (`DFCompactQuantityStepperStyle`: icon-only +/- close together, 24 pt buttons). Tokens: `theme.components.quantityStepper` is a `DFQuantityStepperTokens` with `buttonSize: CGFloat?` and `cornerRadius: CGFloat?` (`nil` inherits the defaults above and `theme.radius.full`). `DFQuantityStepperStyleConfiguration` has `value`, `range`, `isDisabled`, `theme`, `onIncrement`, `onDecrement` and the computed `canIncrement` / `canDecrement`.

---

## DFRadioPickerView

A single-select inline list of labeled radio rows — distinct from `DFPicker`'s menu/wheel presentation. Selection is a `String` matching an option's `id`.

```text
DFRadioPickerOption(id: String, label: String)
DFRadioPickerView(options: [DFRadioPickerOption], selection: Binding<String>)
```

```swift
struct SizePicker: View {
    @State private var size = "md"

    var body: some View {
        DFRadioPickerView(
            options: [
                DFRadioPickerOption(id: "sm", label: "Small"),
                DFRadioPickerOption(id: "md", label: "Medium"),
                DFRadioPickerOption(id: "lg", label: "Large"),
            ],
            selection: $size
        )
    }
}
```

It has no style protocol. `select(optionID:)` is a public method that sets the selection programmatically. The selected row gets the `.isSelected` accessibility trait.

---

## DFCalendarView

A themed month-grid calendar with weekday headers, a 7-column day grid, previous/next month navigation and single-date selection. It respects `@Environment(\.calendar)` and `\.locale`, so the first weekday follows the locale.

```text
DFCalendarView(selection: Binding<Date>,
               displayedMonth: Binding<Date>? = nil,
               minimumDate: Date? = nil,
               maximumDate: Date? = nil,
               @ViewBuilder dayContent: @escaping (Date) -> DayContent = { _ in EmptyView() })
```

Days outside `minimumDate...maximumDate` (compared by day) render disabled and cannot be selected. Omit `displayedMonth` to let the view manage the visible month (it starts on `selection`'s month); pass a binding to jump to a month from outside. `dayContent` is drawn below each day number — use it for event dots.

```swift
struct CalendarExample: View {
    @State private var selected = Date()
    private let events: Set<Int> = [3, 14, 21]

    var body: some View {
        DFCalendarView(
            selection: $selected,
            minimumDate: Date(),
            maximumDate: Date().addingTimeInterval(60 * 60 * 24 * 365)
        ) { date in
            if events.contains(Calendar.current.component(.day, from: date)) {
                Circle().frame(width: 4, height: 4)
            }
        }
    }
}
```

The only built-in style is `.standard` (`DFStandardCalendarViewStyle`, via `.dfCalendarViewStyle(_:)`). `DFCalendarViewStyleConfiguration` provides `displayedMonth`, `monthTitle`, `weeks` (an array of weeks, each an array of `Date?` with `nil` for padding cells), `weekdaySymbols`, `selection`, `today`, `calendar`, `locale`, `minimumDate`, `maximumDate`, `dayContent`, `onSelect`, `onPreviousMonth`, `onNextMonth` and `theme`. There is no calendar token struct.

---

## Liquid Glass availability

Toggle, slider, picker and date picker each ship a `.glass` style declared `@available(iOS 26, macOS 26, *)`. The static shorthand `.glass` is declared under the same availability, so referencing it below iOS 26 / macOS 26 requires an `#available` check. When `theme.materials.preferLiquidGlass` is `false`, the glass styles draw their non-glass color-token appearance instead of a translucent material. See [[Liquid-Glass]].

```swift
struct GlassControls: View {
    @State private var isOn = true

    var body: some View {
        if #available(iOS 26, macOS 26, *) {
            DFToggle("Glass toggle", isOn: $isOn).dfToggleStyle(.glass)
        } else {
            DFToggle("Toggle", isOn: $isOn)
        }
    }
}
```

---

## Accessibility summary

| Control | Label | Value |
|---|---|---|
| `DFToggle` | `label` | "On" / "Off" |
| `DFSlider` | `label`, or "Slider" | current value, `%.0f` |
| `DFCheckbox` | `label`, or "Checkbox"; button trait | "checked" / "unchecked" |
| `DFPicker`, `DFDatePicker` | `label` | native picker value |
| `DFQuantityStepper` | "Quantity"; adjustable (increment/decrement) | the number |
| `DFRadioPickerView` | row text; selected row has `.isSelected` | — |

---

See also: [[Text-Fields-and-Inputs]], [[Forms-and-Validation]], [[Style-System]], [[Liquid-Glass]].
