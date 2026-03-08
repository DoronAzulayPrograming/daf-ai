# CLI Reference (Source-Faithful)

## Canonical Commands
From `Daf/Commands/CommandRouter.cs`:
- `daf create <webapp|webapi|cleanwebapp>`
- `daf generate <type> <fullpath> [options]`
- `daf migrations <add|migrate|rollback> [name]`
- `daf watch [--host ...] [--port ...] [--ws-port ...] [--verbose]`
- `daf download <core|db|firebase|globals>`
- `daf update <core|db|firebase|globals>`
- `daf kill-all`

Aliases:
- `generate` -> `g`
- `download` -> `d`
- `update` -> `u`

Outdated syntax:
- `daf new` is not canonical.

## `create`
- Fails if project already initialized or target directory is not empty.
- Copies template tree and renames template namespace folder to project name.
- Writes `.daf-cli-settings.json` with base folders.
- `create` does not take a project-name argument; project name is inferred from current directory name.

Recommended flow:
1. `mkdir Todolist`
2. `cd Todolist`
3. `daf create webapp`

## `generate` Types
From `GeneratorService`:
- `model|m`
- `class|cl`
- `controller|c`
- `api-controller|ac`
- `dbset|ds` (requires `-m|--model`)
- `component` (creates class+view)
- `class-component|cc`
- `view-component|vc`
- `migrations`

## Generate Path Resolution Rule
Do not prepend base folders manually by default.

Preferred:
- `daf generate controller Todo`
- `daf generate model Entities/Task`

Avoid defaulting to:
- `daf generate controller Controllers/Todo`

Reason:
- CLI prepends configured base folders (`ControllersBaseFolder`, `ModelsBaseFolder`, etc.) automatically.

Use nested paths only for subfolders under base folder.

## Migrations
- `daf migrations add <Name>`
- `daf migrations migrate`
- `daf migrations rollback`

## Watch/Live Reload
- Starts PHP server and websocket live reload integration.
- `daf kill-all` stops managed PHP processes.

## Package Commands
- `download`/`update` manage framework package artifacts under `vendor/`.
