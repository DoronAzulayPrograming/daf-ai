# Best Practices

## Architecture
- Start from CLI templates (`daf create`) instead of hand-rolling bootstrap.
- Keep edits minimal and style-consistent in existing projects.
- Use constructor injection for recurring controller dependencies.
- Keep startup wiring template-faithful unless refactor is requested.

## Routing
- Use `#[Route]` for grouped controllers by default.
- Use explicit method paths only when needed.
- For API grouping, use `#[Route(prefix:'api')]`.

## Pages/Forms
- Generate routed pages as class+view pairs.
- Page classes: extend `Component`, expose public state properties.
- Keep create/edit forms model-bound (`<Form Model="$this->...">`).
- Use `ValidationSummary` as default validation output.
- Avoid unnecessary field-level `ValidationMessage` duplication.
- For typed form models, use validation attributes (`Required`, `Length`, etc.) in class definition.
- Return form-ready model instances on GET (for example `new CreateTaskModel("")`), not `new CreateTaskModel()`.

## Small Mutations
- For delete/toggle/archive in loops, prefer plain HTML POST form with explicit route/path id.
- Keep anti-forgery on mutating actions and forms.

## Models
- Prefer typed property-only model classes by default.
- Do not add constructors unless needed.
- Keep entities in `Models/Entities`, form/view models in `Models/ViewModels`.

## AutoConstruct Usage
- Use positional constructor for simple values.
- Use associative-array hydration for larger/clearer payloads.
- Keep named-argument style out of generated code.

## DB Defaults
- SQLite default file at project root (`Context.db`) unless user asks otherwise.
- `vendor/storage` is internal runtime storage (cache/artifacts), not app DB default.

## Validation Flow
- `if (!$form->Validate($model))` for single-use validation checks.
- On invalid POST, reload full page state and return `BadRequest(Page::class, ...)`.
- Prefer attribute-driven validation over ad-hoc duplicate checks when attributes already express the rule.
