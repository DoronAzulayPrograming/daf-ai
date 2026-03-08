# Project Templates

## `webapp`
Use for server-rendered websites and mixed UI features.

Default shape includes:
- `index.php`
- `<Project>/ApplicationEx.php`
- `<Project>/Controllers/*`
- `<Project>/Views/Pages/*` (page pair style)
- `Views/_Layouts`, `Views/_Imports`, components

## `webapi`
Use for API-focused services.

Default shape includes:
- `ApiControllers/*`
- `#[Route(prefix:'api')]` style in generated API controllers
- JSON response flow via `ApiController`

## `cleanwebapp`
Minimal web app scaffold with less template noise.

## Template Choice Rules
- Full web UI, forms, components: `webapp`
- Pure API or API-first backend: `webapi`
- Minimal clean start: `cleanwebapp`

## Preservation Rule
When modifying an existing project, preserve its current template style and structure unless user requested refactor.
