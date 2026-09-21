# Forms and Validation

DesignFoundation's form layer has four pieces: the `DFFieldValidator` protocol with five built-in validators, `DFFormState` (an `@Observable` store of keyed field values, errors and touched flags), `DFValidatedTextField` (a text field bound to one `DFFormState` field), and `DFValidationState` (the value the input components use to draw error / valid styling). Sources: `Sources/DesignFoundation/Forms/Validation/` and `Inputs/DFValidationState.swift`.

The input components themselves are documented on [[Text-Fields-and-Inputs]] and [[Controls]].

---

## DFValidationState

```swift
public enum DFValidationState: Sendable, Equatable {
    case none
    case error(String)
    case valid
}
```

`DFTextField`, `DFSecureField` and `DFTextArea` take a `validationState:` parameter (default `.none`). `.error(message)` draws the destructive border and shows the message under the field; `.valid` draws the success border. `DFFormState.validationState(for:)` produces one for you.

---

## DFFieldValidator

```swift
public protocol DFFieldValidator: Sendable {
    func validate(_ value: String) -> String?
}
```

Return `nil` when the value is valid, or the error message when it is not.

### Built-in validators

| Validator | Init | Behavior |
|---|---|---|
| `DFRequiredValidator` | `init(message: String = "This field is required")` | Fails when the value is empty after trimming whitespace and newlines |
| `DFEmailValidator` | `init(message: String = "Enter a valid email address")` | Passes an empty value (pair it with `DFRequiredValidator`); otherwise matches `^[A-Z0-9a-z._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$` |
| `DFMinLengthValidator` | `init(minLength: Int, message: String? = nil)` | Fails when `value.count < minLength`. Default message: "Must be at least N characters". An empty value fails |
| `DFMaxLengthValidator` | `init(maxLength: Int, message: String? = nil)` | Fails when `value.count > maxLength`. Default message: "Must be at most N characters" |
| `DFRegexValidator` | `init(pattern: String, message: String, options: NSRegularExpression.Options = [])` | Passes an empty value; fails when the pattern has no match. `message` has no default. An invalid pattern fails validation with `message` |

Each exposes its parameters as `let` properties (`message`, `minLength`, `maxLength`, `pattern`, `options`).

```swift
let validators: [any DFFieldValidator] = [
    DFRequiredValidator(),
    DFEmailValidator(),
    DFMinLengthValidator(minLength: 8, message: "Use at least 8 characters"),
    DFMaxLengthValidator(maxLength: 64),
    DFRegexValidator(pattern: "^[A-Z]{2}\\d{4}$", message: "Format: two letters and four digits"),
]

let firstError = validators.compactMap { $0.validate("nope") }.first
```

### Custom validators

Conform any `Sendable` type to `DFFieldValidator`.

```swift
struct DFNoSpacesValidator: DFFieldValidator {
    var message = "Spaces are not allowed"

    func validate(_ value: String) -> String? {
        value.contains(" ") ? message : nil
    }
}

func usernameRules() -> [any DFFieldValidator] {
    [DFRequiredValidator(), DFMinLengthValidator(minLength: 3), DFNoSpacesValidator()]
}
```

When a field has several validators, `DFFormState` runs them in array order and stops at the first failure, so put the most fundamental rule (usually `DFRequiredValidator`) first.

---

## DFFormState

`@Observable @MainActor public final class DFFormState`. It owns, per field key (a `String`): the current value, the current error, whether the field has been touched, and the validators.

```text
DFFormState(fields: [String: [any DFFieldValidator]] = [:], initialValues: [String: String] = [:])
```

Fields passed in `fields` start with the value `""` unless `initialValues` supplies one.

```swift
@MainActor
func makeForm() -> DFFormState {
    let form = DFFormState(
        fields: [
            "email":    [DFRequiredValidator(), DFEmailValidator()],
            "password": [DFRequiredValidator(), DFMinLengthValidator(minLength: 8)],
        ],
        initialValues: ["email": "jordan@acme.com"]
    )
    // Register another field later
    form.register(field: "name", validators: [DFRequiredValidator()], initialValue: "Jordan")
    return form
}
```

### Properties

| Member | Type | Notes |
|---|---|---|
| `values` | `[String: String]` | `private(set)` |
| `errors` | `[String: String]` | `private(set)`; the current failing message per field |
| `touched` | `Set<String>` | `private(set)` |
| `hasAttemptedSubmit` | `Bool` | `private(set)`; becomes `true` the first time `validate()` (all fields) is called |
| `isValid` | `Bool` | Computed: runs every validator against the current values without changing `errors` or `touched` (handy for enabling a submit button) |

### Methods

| Method | Behavior |
|---|---|
| `register(field:validators:initialValue:)` | Adds or replaces a field's validators. `initialValue` (default `""`) is used only if the field has no value yet |
| `setValue(_:for:markAsTouched:)` | Sets the value. With `markAsTouched: true` (the default) it inserts the field into `touched` and validates it immediately. With `false` it only stores the value |
| `markTouched(_:)` | Marks the field touched and validates it (call from a blur / focus-lost handler) |
| `binding(for:)` | `Binding<String>`; reads `values[field, default: ""]` and writes through `setValue(_:for:)`, so typing marks the field touched and validates on every keystroke |
| `validationState(for:)` | See below |
| `validate(field:markAsTouched:)` | Validates one field; returns `Bool` (`@discardableResult`). `markAsTouched` defaults to `true` |
| `validate()` | Sets `hasAttemptedSubmit = true`, validates every registered field, returns `true` only if all pass (`@discardableResult`) |

There is no `reset()` method.

### What `validationState(for:)` returns

- `.error(message)` — the field has an error **and** (it is touched **or** `hasAttemptedSubmit` is true).
- `.valid` — no error, the field is touched, it has at least one validator, and its value is non-empty.
- `.none` — anything else (untouched fields, or fields without validators, or empty values with no error).

So untouched fields stay quiet until the user interacts with them or presses submit.

### Sample: submit gating

```swift
struct SubmitGatingForm: View {
    @State private var form = DFFormState(fields: [
        "email": [DFRequiredValidator(), DFEmailValidator()],
    ])

    var body: some View {
        VStack(spacing: 16) {
            DFValidatedTextField("Email", field: "email", form: form, placeholder: "you@example.com")

            DFButton("Continue") {
                guard form.validate() else { return }
                print("Submit", form.values["email", default: ""])
            }
            .disabled(!form.isValid)
        }
    }
}
```

---

## DFValidatedTextField

A `DFTextField` wired to one `DFFormState` field.

```text
DFValidatedTextField(_ label: String, field: String, form: DFFormState, placeholder: String = "")
```

It calls `DFTextField(label, text: form.binding(for: field), placeholder: placeholder, validationState: form.validationState(for: field))`. It does not expose leading/trailing slots or a `validationState:` parameter. It is the only `Validated…` wrapper: for `DFSecureField` or `DFTextArea` use `binding(for:)` and `validationState(for:)` directly.

```swift
struct SignInForm: View {
    @State private var form = DFFormState(fields: [
        "email":    [DFRequiredValidator(), DFEmailValidator()],
        "password": [DFRequiredValidator(), DFMinLengthValidator(minLength: 8)],
    ])

    var body: some View {
        VStack(spacing: 16) {
            DFValidatedTextField("Email", field: "email", form: form, placeholder: "you@example.com")

            DFSecureField(
                "Password",
                text: form.binding(for: "password"),
                validationState: form.validationState(for: "password")
            )

            DFButton("Sign in") {
                guard form.validate() else { return }
                print(form.values["email", default: ""], form.values["password", default: ""])
            }
        }
    }
}
```

### Multiline and cross-field rules

```swift
struct RegistrationForm: View {
    @State private var form = DFFormState(fields: [
        "name":     [DFRequiredValidator()],
        "email":    [DFRequiredValidator(), DFEmailValidator()],
        "password": [DFRequiredValidator(), DFMinLengthValidator(minLength: 8)],
        "confirm":  [DFRequiredValidator()],
        "bio":      [DFMaxLengthValidator(maxLength: 280)],
    ])

    private var passwordsMatch: Bool {
        form.values["password", default: ""] == form.values["confirm", default: ""]
    }

    var body: some View {
        VStack(spacing: 16) {
            DFValidatedTextField("Name", field: "name", form: form)
            DFValidatedTextField("Email", field: "email", form: form)

            DFSecureField(
                "Password",
                text: form.binding(for: "password"),
                validationState: form.validationState(for: "password")
            )

            // Cross-field rule: derive the state yourself
            DFSecureField(
                "Confirm password",
                text: form.binding(for: "confirm"),
                validationState: passwordsMatch ? form.validationState(for: "confirm") : .error("Passwords do not match")
            )

            DFTextArea(
                "Bio",
                text: form.binding(for: "bio"),
                placeholder: "Tell us about yourself",
                validationState: form.validationState(for: "bio")
            )

            DFButton("Create account") {
                guard form.validate(), passwordsMatch else { return }
            }
        }
    }
}
```

---

## Validating without DFFormState

For a single field you can skip `DFFormState` and compute a `DFValidationState` yourself. Validators are plain values, so you can call them directly:

```swift
struct InlineValidation: View {
    @State private var email = ""

    private var state: DFValidationState {
        if email.isEmpty { return .none }
        let validators: [any DFFieldValidator] = [DFEmailValidator()]
        for validator in validators {
            if let message = validator.validate(email) { return .error(message) }
        }
        return .valid
    }

    var body: some View {
        DFTextField("Email", text: $email, validationState: state)
    }
}
```

---

## Patterns

- **When to show errors.** Use `binding(for:)` (validates as the user types) with `validationState(for:)` — the error only appears once the field is touched or a submit was attempted. To validate only when a field loses focus, use `setValue(_:for:markAsTouched: false)` while typing and call `markTouched(_:)` on blur.
- **Gating a submit button.** Either disable the button with `form.isValid` (no side effects; note the user then gets no feedback about which field blocks submission), or leave it enabled and call `form.validate()` in the action to surface every error at once.
- **Accessibility.** Error text is a normal `Text` under the field, so VoiceOver reads it after the field's label. Make messages actionable ("Enter a valid email address") rather than terse.

---

See also: [[Text-Fields-and-Inputs]], [[Controls]], [[Buttons]].
