# AI Generation Rules (Operational)

## Mandatory Pre-Generation Checks
1. Classify request type (page, API endpoint, component, middleware, DB feature, refactor).
2. Classify each needed capability:
   - framework built-in
   - app-level pattern to implement in target project
3. Detect project context:
   - new project
   - existing project (preserve style)
4. Choose smallest faithful implementation.

## Standard AI Response Format
1. Understanding the request
2. Chosen Daf approach
3. Template/context decision
4. Files to create/modify
5. Registrations/route/middleware changes
6. Implementation code/skeleton
7. Why this matches Daf conventions
8. Optional next steps

## Project Creation Rules
- Use `daf create <webapp|webapi|cleanwebapp>`.
- Prefer `webapp` for server-rendered forms/pages/components.
- Prefer `webapi` for API-first scope.
- Keep startup wiring aligned with template style by default (controller registration in `index.php` for simple template-style apps).
- Do not generate `daf create webapp <ProjectName>`; Daf infers project name from current directory.
- If user explicitly requests a Daf app, do not generate generic standalone PHP app structures (`public/index.php` + raw PDO) as the primary solution.

## CLI Generate Rules
- Use canonical `daf generate` types from CLI.
- Do not prepend base folders by default in path arguments.
- Use nested subpaths only when user asks for subfolder organization.

## Page and Component Rules
- Routed page => pair (`<Name>Page.php` + `<Name>Page.view.php`).
- Page class extends `DafCore\Component` with public state properties.
- No constructor-based page state pattern.

## Form Binding Rules
- Use `<Form Model="$this->ModelProp">` for typed user-input forms.
- Form model must be page-owned/component-owned state.
- Do not bind plain loop variables as default form model.
- Do not instantiate objects inline in component attributes.

## Small Mutation Form Selection Rule
For delete/toggle/archive inside lists:
- default to plain HTML POST form
- prefer explicit route/path id in action URL
- include anti-forgery token when required
- keep controller binding route/query scalar or verified pattern

## HTML vs Component Attribute Rule
- HTML attributes: lowercase (`method`, `action`, `id`, `class`).
- Daf component parameters: framework-defined names (for example `Model`, `For`, `ClientSideValidation`).
- Never invent component parameters.
- For bound inputs, keep `For` as model path (for example `For="Name"`), not PHP expression values.

## Validation Rules
- Validate typed POST models before persistence.
- For typed request-body action models, use types that extend `DafCore\\AutoConstruct`.
- Normalize important string fields before validation when business rules require trimmed values (for example `trim($task->Name)`).
- Prefer direct boolean check when validation used once:
  - `if (!$this->form->Validate($model)) { ... }`
- Re-render invalid POST with full page state using `BadRequest(Page::class, ...)`.
- Include validation UI (`ValidationSummary` default).
- Put core form validation rules on model attributes (`Required`, `Length`, etc.) rather than duplicating controller checks.
- For form-bound typed properties, return initialized model instances on GET (for example `new CreateTaskModel("")`).

## AutoConstruct Rules
- Supported creation: positional or associative-array.
- Not supported convention: named-argument construction.
- Prefer positional for one/few simple values.

## DB Rules
- Entities and view-models default to property-only typed classes.
- SQLite default path (unspecified by user): project root file such as `Context.db`.
- Do not use `vendor/storage` as default app DB folder.
- `AppContext` should usually remain constructor-free unless custom behavior is required.
- Use canonical DB namespaces:
  - `DafDb\\Context\\DbContext`
  - `DafDb\\Query\\DbSet`
  - `DafDb\\Context\\SqliteContext`
- Prefer `DbContext` + `DbSet` data access for Daf application generation; raw PDO SQL is fallback only when user explicitly asks for non-Daf/plain-PHP style.

## Service Registration Rules
- Framework already registers default form services (`IFormValidator`/`FormValidator`) in `Application`.
- Do not generate redundant re-registration unless user asks to override defaults.
- Use only DI methods that exist in the current Daf source (`AddSingleton`, `AddScop`); do not invent `AddScoped`.

## Existing Project Preservation
- Preserve naming, routing style, folder conventions, and host/layout pipeline unless user explicitly asks to refactor.

## Response Scope Rule (Template-Aware)
- When project was created with `daf create webapp`, do not list all scaffolded template files as \"files to create\".
- Show only files that the user must add or modify beyond the generated template baseline.
