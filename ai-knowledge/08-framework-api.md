# Framework API Reference (Curated)

Only built-in APIs from framework packages are listed here.

## Application / Startup (`DafCore`)
- `Application`
  - `Run()`
  - `AddAntiForgeryToken()`
  - `AddGlobalMiddleware(callable)`
  - properties: `Router`, `Services`, `ViewManager`
- `ServicesProvidor` / DI container usage

## Routing (`DafCore\Routing`)
- `Router`
  - `RegisterControllers(array)`
  - `Get/Post/Put/Delete(path, ...callback)`
  - `AddMiddleware(callable)`
- route path params use `:name` style.

## Controller Attributes (`DafCore\Controllers\Attributes`)
- `Route(path: "", prefix: "")`
- `HttpGet(path: ?string = null)`
- `HttpPost(path: ?string = null)`
- `HttpPut`, `HttpDelete`
- `AntiForgeryValidateToken`
- `Layout`
- `Placeholder`

## Controllers
- `Controller` (view/page responses)
  - `Ok`, `BadRequest`, `Created`, `NotFound`, `Unauthorized`, `Forbidden`, `Redirect`, `RedirectBack`
- `ApiController` (JSON/status responses)

## Components / Rendering
- `Component`
- form components (`Form`, input components, `ValidationSummary`, `ValidationMessage`, `AntiForgeryToken`, `FlashSummary`)
- routing components (`RouterView`, `RouteView`, `PageView`, `Found`, `NotFound`)

## Forms / Validation (`DafCore\Forms`)
- `IFormValidator`
  - `Validate`, `ValidateFresh`, `Error`, `Field`, `HasErrors`, `Clear`
- `FormValidator`
- `FormContext`
- feedback via `IFormFeedback` (flash-backed implementation)
- default registration of form validator services is done by `Application` system services.

## Validation Attributes (`DafCore\Attributes`)
- `Required`
- `Length` (`min` / `max`)
- `NotEmpty`
- `DisplayName`
- and other validation attributes under `DafCore\Attributes`

## Data Construction
- `AutoConstruct`
  - supports positional and associative-array hydration
  - does not define named-argument constructor semantics

## Database (`DafDb`)
- `DbContext`
- `DbSet`
- `Context` providers (for example `SqliteContext`)
- attributes: `Table`, `PrimaryKey`, `AutoIncrement`, etc.

## Globals (`DafGlobals`)
Use utility types/services from `DafGlobals` as needed (dates, IO helpers, collections, etc.).

## Built-in vs App-Level Warning
Examples like `RateLimit`, `Auth`, `AuthorizedView` in `DafWebsite` are app-level implementations.
They are not framework built-ins unless present in `DafCore`/`DafDb`/`DafGlobals`.
