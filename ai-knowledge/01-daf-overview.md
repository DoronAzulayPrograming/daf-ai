# Daf Overview

## What Daf Is
Daf is a PHP application platform with:
- A CLI (`Daf/`) for project creation, generation, migrations, package operations, and watch/live-reload.
- Framework packages (`DafCore`, `DafDb`, `DafGlobals`) consumed from `vendor/`.
- Real usage reference (`DafWebsite/`) that demonstrates production-style patterns.

## Hard Separation
- Built-in framework capability: only what exists in `DafCore`, `DafDb`, `DafGlobals`.
- App-level pattern: any class/attribute/component from `DafWebsite` unless it also exists in framework packages.

## Runtime Wiring Pattern
Typical web app startup:
1. `require_once "./vendor/autoloader.php"`
2. instantiate `ApplicationEx`
3. register services/controllers/routes (project-specific)
4. optionally `AddAntiForgeryToken()`
5. `Run()`

## Core Architectural Shape
- Router dispatches controller actions or minimal view routes.
- Controllers return views/pages via `Controller::Ok`, `BadRequest`, etc.
- Pages/components are Daf components; routed pages are usually class+view pairs.
- Typed request models are hydrated through `AutoConstruct`.
- Validation is server-side through `IFormValidator` + form feedback components.
- Persistence is through `DbContext` + `DbSet` + provider context (`SqliteContext`, etc.).

## Default Generation Targets
- Web UI app: server-rendered pages/components with controller routes.
- Web API app: `ApiController` + `#[Route(prefix:'api')]` patterns.

## Canonical vs Repository Layout
- Canonical app runtime: `vendor/DafCore`, `vendor/DafDb`, `vendor/DafGlobals`.
- Repository folders are development sources and examples.
