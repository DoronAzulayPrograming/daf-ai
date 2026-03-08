# Daf Architectural Decision Model

Use this decision model before generating code.

## 1) Feature Classification
Classify request as one or more:
- static/minimal page
- server-rendered page with state
- reusable component
- grouped feature area (controller)
- API endpoint surface
- database-backed feature
- middleware/cross-cutting concern
- auth/authz flow
- startup/configuration

If request explicitly asks for a Daf project/app, lock architecture to Daf patterns and do not switch to generic plain-PHP architecture.

## 2) Built-in vs App-Level Classification
For each required capability ask:
- Does it exist in `DafCore` / `DafDb` / `DafGlobals`?
- Or is it only demonstrated in `DafWebsite`?

If app-level only: generate implementation in target project; do not claim built-in availability.

## 3) Page vs Controller vs Minimal Route
- Simple one-off static view: minimal route may be enough.
- Multi-action feature area: controller with `#[Route]`.
- API feature: `ApiController` + `#[Route(prefix:'api')]`.
- Existing style wins in existing projects.

## 4) Form Strategy Decision
Ask:
1. Is this a real typed input form with validation? -> `<Form Model="...">`.
2. Is this a small list mutation (delete/toggle/archive)? -> plain HTML form with explicit route/path id.

Never use loop render variables as default Daf form model state.

## 5) Binding Strategy Decision
- Route/query scalar binding by parameter name for simple identifiers.
- Typed `AutoConstruct` model for request body contracts.
- Do not assume scalar POST-body binding unless explicitly verified.
- If typed body model does not extend `AutoConstruct`, do not assume Daf will hydrate it automatically.

## 6) Validation/Mutation Decision
- Validate before persistence.
- Invalid: rebuild full page state and return `BadRequest(Page::class, ...)`.
- Mutations: anti-forgery token + anti-forgery validation attribute.
- Prefer model-attribute validation as primary rule source for typed form models.
- If `Validate(...)` result is used once, inline boolean check rather than temporary variable.
- When business rule treats whitespace-only as invalid, normalize fields before validation (for example trim).

## 7) AutoConstruct Instantiation Decision
- Single/few simple values: positional constructor.
- Many properties/clarity: associative-array hydration.
- Never named-argument constructor style.

## 7.1) Form-Ready Instance Checkpoint
Before rendering a page with `<Form Model="...">`:
- Are bound typed properties initialized on the instance?
- If not, initialize in controller GET return (for example `new CreateTaskModel("")`).
- Avoid returning `new Model()` when bound typed properties are uninitialized.

## 8) Database Introduction Threshold
Only add DB when persistence/querying is required.
If feature is static/presentational, keep DB out.

For Daf DB-backed features, default to `DbContext` + `DbSet` patterns before considering raw PDO.

## 9) Preservation and Refactor Threshold
Default to minimal compatible edits.
Refactor only when repeated complexity or user request justifies it.

## 9.1) Startup/DI Checkpoint
- Avoid redundant framework-default registrations (for example default `IFormValidator`).
- Keep startup style aligned with current project/templates (simple apps often register controllers in `index.php`).

## 10) Architectural Priority Order
1. What is user building?
2. Which existing Daf pattern best matches?
3. Smallest faithful implementation?
4. Which registrations change?
5. What keeps future maintenance clean?
