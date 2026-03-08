# Database and Data Access

## Core Building Blocks
- `DbContext` subclass exposes public `DbSet` properties.
- Each `DbSet` class uses `#[Table(model: ...)]`.
- Entities are PHP classes, commonly extending `AutoConstruct`.

## Typical Pattern
1. Define entity in `Models/Entities`.
2. Define `DbSet` and `AppContext` property.
3. Register context service in `ApplicationEx`.
4. Use context in controllers via constructor injection.

## AppContext Class Shape
- Keep `AppContext` minimal by default:
  - extend `DbContext`
  - public `DbSet` properties
- Do not add a custom constructor unless a real project-specific need exists.
- No manual `parent::__construct(...)` boilerplate by default.

## Providers
Daf supports provider contexts (for example `SqliteContext`).
Do not force one provider globally; choose based on project needs.

## SQLite Default
If user does not request otherwise, default to project-root DB filename:
- `Context.db`

Do not default user DB files to `vendor/storage`.

## Migrations
CLI:
- `daf migrations add <Name>`
- `daf migrations migrate`
- `daf migrations rollback`

## AutoConstruct Entity Creation Style
Supported:
- positional: `new Task(trim($task->Name))`
- associative array: `new Task(['Name' => trim($task->Name)])`

Not supported as Daf convention:
- named-argument style like `new Task(Name: ...)`

Prefer positional for one/few simple ordered values.
Use associative array when many properties improve clarity.

## Property Shape Defaults
Default class shape for entities and view-models:
- typed public properties
- no default initializers unless required by project convention
- no boilerplate constructor by default

Form-bound typed models still require form-ready instance initialization before rendering.

For controller action typed request-body binding, DTO/view-model should extend `DafCore\AutoConstruct`.
