# Pages and Components

## Routed Page Rule
A routed page should be a page pair:
- `<Name>Page.php`
- `<Name>Page.view.php`

Page class rules:
- Must extend `DafCore\Component`.
- Must expose render state as plain public properties.
- Do not generate constructor-based page-state DTO patterns.

## Page State Ownership
For form pages, the page/component owns the form model property.

Example:
- `public CreateTaskModel $Task;`
- `<Form Model="$this->Task" ...>`

Do not instantiate form models inline in view attributes.

## Component Attribute Rules in `.view.php`
Allowed attribute values for Daf components:
- Primitive literals (`"text"`, `123`, `true`)
- Existing in-scope variables
- Page/component state (`$this->X`)
- Explicitly resolvable page-owned indexed state when intentionally supported

Disallowed default patterns:
- `new ...` inline object construction in component attributes
- Arbitrary expression-heavy execution in attributes
- Treating attribute values as a general PHP execution context

## HTML Attributes vs Daf Component Parameters
- Daf component parameters are uppercase-named attributes (for example `Model`, `ClientSideValidation`, `For`).
- Standard HTML attributes stay lowercase (for example `method`, `action`, `id`, `class`).

## Form Component Rules
- Use `<Form Model="...">` for real typed input forms (create/edit workflows).
- If `ClientSideValidation="true"` is used, `<Form>` must have an `id`.
- Include `<ValidationSummary />` by default for form validation output.
- Do not add `ValidationMessage` under every field by default unless layout requires explicit per-field placement.
- Input components already render invalid feedback by default (`InputBase`).
- For bound input components, `For` should be model-path style (for example `For="Name"`), not PHP expressions.

## Input `id` Rule
Do not generate input `id` attributes by default unless needed for label `for`, JS hooks, or explicit accessibility/design requirements.

## Small Mutation Form Rule
For delete/toggle/archive inside loops, prefer simple HTML form:
- `<form method="post" action="/Todo/Delete/{id}">`
- `<AntiForgeryToken />`

Do not default to `<Form Model="$loopVar">` for repeated list-item mutations.

## Loop Variable Binding Rule
- A plain `foreach` loop variable is render-time scope, not default bindable form model state.
- If model binding is needed, bind from page-owned state (`$this->...`), not from arbitrary loop variables.

Invalid examples:
- `<Input Text For="$this->Task->Name" />`
- `<TextInput For="$this->Task->Name" />`

Correct examples:
- `<TextInput For="Name" />`
- `<Input Type="text" For="Name" />`
