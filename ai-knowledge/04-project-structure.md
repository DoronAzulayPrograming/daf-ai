# Project Structure Conventions

## Typical Daf App Layout
- `index.php`
- `.daf-cli-settings.json`
- `vendor/`
- `<ProjectName>/ApplicationEx.php`
- `<ProjectName>/Controllers/` and/or `<ProjectName>/ApiControllers/`
- `<ProjectName>/Views/Pages/`, `Views/Components/`, `Views/_Layouts/`, `Views/_Imports.view.php`
- `<ProjectName>/Models/`
- `<ProjectName>/AppContext.php` (if using DB)
- `Migrations/` (when migrations are used)

## Framework Package Consumption
Runtime package namespaces come from `vendor/`:
- `DafCore`
- `DafDb`
- `DafGlobals`

Do not generate code using repository wrapper folder names as namespaces.

## Recommended Model Organization
- Entities: `Models/Entities/*`
- ViewModels/DTOs: `Models/ViewModels/*`

## SQLite Default Location
If user does not request a custom path, default to a project-root file, for example:
- `Context.db`

Do not default user DB files to `vendor/storage`.

## `vendor/storage` Usage
Treat `vendor/storage` as runtime/internal artifacts (for example route cache), not the default location for application business data.
