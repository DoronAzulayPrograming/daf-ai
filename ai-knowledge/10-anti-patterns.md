# Anti-Patterns

## Framework Fidelity
- Treating `DafWebsite` app classes as built-in framework APIs.
- Teaching repo container names as runtime package namespaces.
- Falling back to generic plain-PHP architecture (`public/index.php`, raw `PDO`, ad-hoc routing) when user requested a Daf app.

## CLI Misuse
- Using `daf new` as canonical command.
- Prepending base folders by default in `daf generate` paths (`Controllers/...`, `Models/...`).

## Routing Mistakes
- Replacing inferred grouped route `#[Route]` with `#[Route("/")]` without explicit root requirement.
- Ignoring controller base path in action URLs.
- Defaulting small mutations to weak query patterns when explicit route parameter path is cleaner.

## Binding Mistakes
- Assuming scalar POST body binding for `int $id`.
- Confusing route/query scalar binding with request body model hydration.
- Binding plain loop variables as Daf `<Form Model="...">` state.

## Form/Validation Mistakes
- Instantiating objects inline in component attributes.
- Generating `ValidationMessage` under every input by default.
- Duplicating validation feedback without reason.
- Omitting anti-forgery on mutating POST forms/actions.
- Returning form page with `new Model()` when typed bound fields are uninitialized.
- Defining form model without validation attributes, then compensating with scattered manual checks.
- Validating raw untrimmed string fields when business rule should reject whitespace-only input.
- Using non-existent component syntax such as `<Input Text ...>`.
- Using `For` with PHP expressions like `For="$this->Task->Name"` instead of model paths like `For="Name"`.

## Model/Entity Mistakes
- Named-argument AutoConstruct creation.
- Generating unnecessary constructors for normal `AutoConstruct` classes.
- Passing empty arrays to `AutoConstruct` with no value.
- Using typed action/body models that do not extend `AutoConstruct` when expecting Daf request-body model binding.

## Startup/DI Mistakes
- Re-registering framework default services (`IFormValidator` -> `FormValidator`) with no override intent.
- Adding unnecessary `AppContext` constructor boilerplate only to call parent constructor.
- Generating non-framework DI calls (for example `GetService(...)` instead of Daf `GetOne(...)` patterns).
- Using non-existent DI API names like `AddScoped(...)` when current Daf source exposes `AddSingleton(...)`/`AddScop(...)`.

## Response Quality Mistakes
- Listing all template-generated files as new files to create after `daf create webapp` instead of only actual add/modify deltas.

## Data/Storage Mistakes
- Defaulting SQLite DB files to `vendor/storage`.
- Treating route cache storage as user business data location.
- Bypassing `DbContext`/`DbSet` and writing direct SQL/PDO as the default path for Daf project generation.
