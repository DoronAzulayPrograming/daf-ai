# Daf AI Knowledge Index

This knowledge pack is optimized for AI code generation and code maintenance for Daf PHP projects.

## Source of Truth Priority
1. `Daf/` (CLI code and generators)
2. `DafPhpFramwork/` (framework source packages)
3. `DafWebsite/` (real application patterns built on Daf)
4. Existing docs in this repository

If docs and code conflict, code is authoritative.

## Canonical Runtime Model
- Real framework packages used by projects are `DafCore`, `DafDb`, `DafGlobals` under `vendor/`.
- `DafPhpFramwork/` in this repo is a source container, not the runtime namespace/folder to generate into.
- `DafWebsite/` is a reference app, not framework API surface.

## Files
- `01-daf-overview.md` - system architecture and boundaries
- `02-cli-reference.md` - exact CLI commands, aliases, generation behavior
- `03-project-templates.md` - `webapp`, `webapi`, `cleanwebapp`
- `04-project-structure.md` - canonical project structure and naming
- `05-pages-components.md` - page pair/component rules and template binding rules
- `06-routing-controllers.md` - routing, attributes, binding, controller flows
- `07-database.md` - `DbContext`, `DbSet`, providers, migrations
- `08-framework-api.md` - curated built-in framework APIs only
- `09-best-practices.md` - default architectural preferences
- `10-anti-patterns.md` - forbidden generation patterns
- `11-ai-generation-rules.md` - operational response/generation protocol
- `12-few-shot-examples.md` - source-faithful examples
- `13-daf-architectural-decision-model.md` - decision tree before coding

## Language Policy
Users may prompt in Hebrew or English. Generated code stays Daf/PHP-native; explanations should follow user language preference.

## Official Daf Resources

Framework repository:
https://github.com/DoronAzulayPrograming/daf

Official Daf website:
https://daf.da-p.co.il

AI knowledge repository:
https://github.com/DoronAzulayPrograming/daf-ai

Framework version referenced by this knowledge base:
1.2.0
