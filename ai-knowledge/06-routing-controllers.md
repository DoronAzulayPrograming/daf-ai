# Routing and Controllers

## Controller Route Defaults
For normal grouped controllers, prefer:
- `#[Route]`

Daf infers base path from controller name:
- `TodoController` -> `/Todo`

Only specify explicit route path when intentionally overriding this.

Do not replace inferred routing with `#[Route("/")]` unless root grouping is explicitly requested.

## API Controller Prefix Convention
For APIs, default to:
- `#[Route(prefix:'api')]`

This keeps controller-name routing while adding `/api` prefix.

## Action Route Style
Use `Http*` attributes with optional subpath:
- `#[HttpGet]`
- `#[HttpPost("Create")]`
- `#[HttpPost("Delete/:id")]`

Route parameter syntax in Daf router is `:id`.

## Action URL Rule in Views
Action URLs must respect inferred controller base path.

Example with `TodoController` + `#[Route]`:
- create: `/Todo/Create`
- delete: `/Todo/Delete/5`

Do not generate `/Create` or `/Delete/5` unless root design is intentional.

## Controller Return Style
Preferred Daf style:
- `return $this->Ok(Page::class, Tasks: $tasks, Task: $task);`
- `return $this->BadRequest(Page::class, ...);`

Named parameters are the idiomatic default. Associative array passing is not preferred in generated code.

## Dependency Injection Style
Prefer constructor injection for recurring controller dependencies:
- `AppContext`
- `IFormValidator`
- `Session`
- flash/message services

Keep action parameters focused on request-bound data (route/query/body models) and occasional one-off DI.

## ApplicationEx Service Registration Rule
- Do not re-register framework defaults unless overriding behavior.
- `IFormValidator`/`FormValidator` are already registered by `Application` system services.
- Add explicit `IFormValidator` registration only when intentionally replacing default implementation.

## Controller Registration Placement
- In template-faithful simple apps, prefer controller registration in `index.php` (template style).
- Use `ApplicationEx` registration methods when project structure intentionally centralizes startup wiring.

## Binding Semantics (Router)
Resolution order is effectively:
1. DI by type when service exists
2. scalar by name from route/query (`$routeParams + queryParams`)
3. typed `AutoConstruct` model hydrated from request body array

Do not assume scalar POST body binding for `int $id` unless id is in route/query.
For typed action/body binding from request body, model type must extend `DafCore\AutoConstruct`.

## Validation and Invalid POST Flow
Pattern:
1. Receive typed model
2. Normalize important string fields before validation when needed (for example `trim($model->Name)`).
3. `if (!$this->form->Validate($model))`
4. Re-load full page state
5. Return `BadRequest(Page::class, ...)`

Avoid odd wrappers like `BadRequest($this->Ok(...))`.

## Mutation Safety
For mutating POST actions:
- Add `#[AntiForgeryValidateToken]`
- Include `<AntiForgeryToken />` in form
- Validate typed inputs before persistence
- Return/redirect using project-consistent flow
