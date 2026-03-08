# Task Recipes

## Create page pair

Inspect an existing Daf page example, then create `Page.php` and `Page.view.php` together. The page class should extend `DafCore\Component` and expose state through public properties.

## Create controller

Inspect an existing controller example and use attribute routing. Keep route definitions explicit and return framework-supported responses only.

## Create CRUD page

Start from an existing page pair and a controller. Add list, create, edit, and delete flows using Daf forms, source-backed routes, and validation that returns `BadRequest(Page::class, ...)` when invalid.

## Add database entity

Model the entity after existing DafDb usage. Follow established entity, context, and migration conventions from the local source before adding properties or relationships.

## Add form validation

Use existing Daf form components and source-backed validation flow. Return validation errors through the expected bad-request page response rather than inventing custom error handling.
