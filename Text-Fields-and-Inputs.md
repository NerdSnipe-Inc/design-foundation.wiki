# Text Fields and Inputs

This page documents the text-entry components — `DFTextField`, `DFSecureField`, `DFTextArea` — and the shared `DFValidationState` they use to show validation feedback. The other input controls (`DFToggle`, `DFSlider`, `DFPicker`, `DFDatePicker`, `DFCheckbox`, `DFQuantityStepper`, `DFRadioPickerView`, `DFCalendarView`) are on [[Controls]]. Keyed form state and validators are on [[Forms-and-Validation]]. The docs-site overview is at [Inputs](https://nerdsnipe-inc.github.io/design-foundation/#inputs).

All components read the active `DFTheme` from `@Environment(\.dfTheme)`, so they follow whichever `.dfThemePreset(_:)` or `.dfTheme(_:)` is set above them. Each honors SwiftUI's `.disabled(_:)` (through `@Environment(\.isEnabled)`) by dimming to 50% opacity.

---

## DFValidationState

```swift
public enum DFValidationState: Sendable, Equatable {
    case none
    case error(String)
    case valid
}
```

Source: `Sources/DesignFoundation/Inputs/DFValidationState.swift`. There is no `.idle` case — the neutral state is `.none`.

| Case | Built-in outlined / filled styles |
|---|---|
| `.none` | Border is `theme.colors.border` (outlined) or clear (filled); focused border is `theme.colors.primary` at 2 pt |
| `.valid` | Border is `theme.colors.success` |
| `.error(message)` | Border is `theme.colors.destructive`; `message` is rendered below the field in `theme.colors.destructive` at the caption size |

```swift
struct SignupEmailField: View {
    @State private var email = ""

    private var state: DFValidationState {
        if email.isEmpty { return .none }
        return email.contains("@") ? .valid : .error("Enter a valid email address")
    }

    var body: some View {
        DFTextField("Email", text: $email, placeholder: "you@example.com", validationState: state)
    }
}
```

For form-wide state (touched tracking, validators, submit gating) use `DFFormState`, which produces a `DFValidationState` per field — see [[Forms-and-Validation]].

---

## DFTextField

A single-line text input. It has four initializers (all in `Inputs/TextField/DFTextField.swift`). `placeholder` defaults to `""` and `validationState` defaults to `.none` in every one.

```text
// 1. Plain
DFTextField(_ label: String, text: Binding<String>, placeholder: String = "",
            validationState: DFValidationState = .none)

// 2. Leading and trailing accessory views
DFTextField(_ label: String, text: Binding<String>, placeholder: String = "",
            validationState: DFValidationState = .none,
            @ViewBuilder leading: () -> Leading, @ViewBuilder trailing: () -> Trailing)

// 3. Leading only
DFTextField(..., @ViewBuilder leading: () -> Leading)

// 4. Trailing only
DFTextField(..., @ViewBuilder trailing: () -> Trailing)
```

The `leading:` / `trailing:` labels are required. Without them, an unlabeled trailing closure is ambiguous between the overloads.

A non-empty `label` is drawn above the field in the caption style; an empty label draws nothing there. The VoiceOver label is the `label`, or the `placeholder` when the label is empty.

```swift
struct TextFieldExamples: View {
    @State private var name = ""
    @State private var query = ""
    @State private var amount = ""
    @State private var website = ""

    var body: some View {
        VStack(spacing: 16) {
            DFTextField("Full name", text: $name, placeholder: "Jordan Lee")

            DFTextField("Search", text: $query, leading: {
                Image(systemName: "magnifyingglass")
            })

            DFTextField("Amount", text: $amount, trailing: {
                Text("USD")
            })

            DFTextField("Website", text: $website, leading: {
                Image(systemName: "globe")
            }, trailing: {
                if !website.isEmpty {
                    Button { website = "" } label: {
                        Image(systemName: "xmark.circle.fill")
                    }
                    .buttonStyle(.plain)
                }
            })
        }
    }
}
```

### Style variants

Set a style with `.dfTextFieldStyle(_:)` on the field or any ancestor (it flows through `@Environment(\.dfTextFieldStyle)`). The default is `.outlined`.

| Static shorthand | Type | Availability | Look |
|---|---|---|---|
| `.outlined` (default) | `DFOutlinedTextFieldStyle` | all | `theme.colors.surface` fill with a 1 pt border (2 pt when focused) |
| `.filled` | `DFFilledTextFieldStyle` | all | Surface fill, no border until focused or validated; disabled fill is `theme.colors.interactiveDisabled` |
| `.glass` | `DFGlassTextFieldStyle` | iOS 26+ / macOS 26+ | Translucent `theme.materials.surfaceMaterial` background with white strokes |

```swift
struct TextFieldStyles: View {
    @State private var text = ""

    var body: some View {
        VStack(spacing: 16) {
            DFTextField("Outlined", text: $text)
            DFTextField("Filled", text: $text).dfTextFieldStyle(.filled)

            if #available(iOS 26, macOS 26, *) {
                DFTextField("Glass", text: $text).dfTextFieldStyle(.glass)
            }
        }
    }
}
```

`.glass` is declared `@available(iOS 26, macOS 26, *)`, so guard it with `#available` when your deployment target is lower. The glass style reads `theme.materials.preferLiquidGlass`; when that flag is `false` it draws the same border colors and `theme.colors.surface` fill as the outlined style instead of a translucent material.

### Writing a custom style

`DFTextFieldStyle` has one requirement, `makeBody(configuration:)`. `DFTextFieldStyleConfiguration` carries `label`, `placeholder`, `fieldContent` (the already-built native field as `AnyView`), `leadingContent` and `trailingContent` (optional `AnyView`), `isFocused`, `isDisabled`, `validationState` and `theme`. The modifier requires `Sendable` conformance.

```swift
struct UnderlineTextFieldStyle: DFTextFieldStyle, Sendable {
    func makeBody(configuration: DFTextFieldStyleConfiguration) -> some View {
        let theme = configuration.theme
        VStack(alignment: .leading, spacing: theme.spacing.xs) {
            if !configuration.label.isEmpty {
                Text(configuration.label)
                    .font(theme.typography.caption.font)
                    .foregroundStyle(theme.colors.textSecondary)
            }
            HStack(spacing: theme.spacing.sm) {
                configuration.leadingContent
                configuration.fieldContent
                configuration.trailingContent
            }
            Rectangle()
                .fill(configuration.isFocused ? theme.colors.primary : theme.colors.border)
                .frame(height: configuration.isFocused ? 2 : 1)
            if case .error(let message) = configuration.validationState {
                Text(message)
                    .font(theme.typography.caption.font)
                    .foregroundStyle(theme.colors.destructive)
            }
        }
    }
}

struct UnderlineDemo: View {
    @State private var name = ""

    var body: some View {
        DFTextField("Name", text: $name)
            .dfTextFieldStyle(UnderlineTextFieldStyle())
    }
}
```

### Component tokens

`theme.components.textField` is a `DFTextFieldTokens` with optional `cornerRadius`, `horizontalPadding`, `verticalPadding`, `inputStyle` and `labelStyle` (`DFTextStyle?`). The struct exists and is part of `DFComponentTokens`, but none of the built-in text field styles currently read it (a search of `Sources/DesignFoundation` finds no use outside its declaration). Read it from your own custom style if you want per-theme overrides. Corner radius, padding and fonts in the built-in styles come from `theme.radius.md`, `theme.spacing.md` / `.sm` and `theme.typography.body` / `.caption`.

---

## DFSecureField

A password field with a built-in show/hide (reveal) button. One initializer:

```text
DFSecureField(_ label: String, text: Binding<String>, placeholder: String = "",
              validationState: DFValidationState = .none)
```

It swaps between a native `SecureField` and `TextField` on the same binding when the reveal button is tapped. The reveal state is internal to the view. It does not wrap `DFTextField` and has no leading/trailing slots.

```swift
struct PasswordExample: View {
    @State private var password = ""

    var body: some View {
        DFSecureField(
            "Password",
            text: $password,
            placeholder: "At least 8 characters",
            validationState: password.count >= 8 ? .valid : .none
        )
    }
}
```

Styles are set with `.dfSecureFieldStyle(_:)` (`\.dfSecureFieldStyle`): `.outlined` (default, `DFOutlinedSecureFieldStyle`), `.filled` (`DFFilledSecureFieldStyle`) and `.glass` (`DFGlassSecureFieldStyle`, iOS 26+ / macOS 26+). `DFSecureFieldStyleConfiguration` has `label`, `placeholder`, `fieldContent`, `isRevealed`, `onToggleReveal`, `isFocused`, `isDisabled`, `validationState` and `theme`. Custom styles conform to `DFSecureFieldStyle` and must also be `Sendable`.

---

## DFTextArea

A multiline input built on `TextEditor`, drawn to match the outlined `DFTextField`. Use it for bios, notes and comments.

```text
DFTextArea(_ label: String, text: Binding<String>, placeholder: String = "",
           minLines: Int = 3, maxLines: Int = 8,
           validationState: DFValidationState = .none)
```

`minLines` / `maxLines` set the minimum and maximum height (the height is approximated from the body font's line spacing, not a hard line count). The placeholder is drawn while the text is empty. The border colors follow `DFValidationState` the same way as the text field, and an `.error` message shows below.

```swift
struct BioEditor: View {
    @State private var bio = ""

    var body: some View {
        DFTextArea(
            "Bio",
            text: $bio,
            placeholder: "Tell your story…",
            minLines: 4,
            maxLines: 10,
            validationState: bio.count > 280 ? .error("Keep it under 280 characters") : .none
        )
    }
}
```

`DFTextArea` has no style protocol, no `.dfTextAreaStyle` modifier and no glass variant; its appearance comes straight from theme tokens.

---

## Accessibility

- `DFTextField` and `DFSecureField` set `accessibilityLabel` to `label`, falling back to `placeholder` when the label is empty. `DFTextArea` does the same.
- The error text is real `Text` in the view tree, so VoiceOver reads it after the field.
- Focus is tracked with `@FocusState`; the built-in styles draw a 2 pt border on focus, and the native field inside is created with `.focusEffectDisabled()`.
- Disabled fields are dimmed to 50% opacity and use `theme.colors.textDisabled` for text.

---

## Where next

- [[Controls]] — toggles, sliders, pickers, date pickers, checkbox, stepper, radio list, calendar.
- [[Forms-and-Validation]] — `DFFormState`, `DFValidatedTextField` and the five built-in validators.
- [[Style-System]] — how style protocols, `Any…Style` type erasure and environment propagation work.
- [[Liquid-Glass]] — the `.glass` styles and their availability.
