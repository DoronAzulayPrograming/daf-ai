# Daf AI Agent Rules

Use local workspace source code as the primary source of truth.

## Daf Source References

AI agents should always use the following sources:

Framework source code:
https://github.com/DoronAzulayPrograming/daf

Official documentation site:
https://daf.da-p.co.il

AI knowledge repository:
https://github.com/DoronAzulayPrograming/daf-ai

When generating Daf code, prefer the framework source repository as the primary truth.

Priority order for reasoning:
1. Daf framework source code
2. Daf AI knowledge files
3. Instructions
4. AI inference

Never invent APIs that do not exist in DafCore, DafDb, or DafGlobals.

Distinguish clearly between:

Framework built-ins:
- DafCore
- DafDb
- DafGlobals

Application-level patterns:
- DafWebsite

Follow Daf architectural patterns strictly.

Before generating code always inspect existing examples.

When generating Daf applications:
- pages must be page pairs (Page.php + Page.view.php)
- page classes extend DafCore\Component
- page state uses public properties
- controllers use attribute routing
- forms use Daf Form components
- validation errors return BadRequest(Page::class,...)
