# DAF AI KNOWLEDGE

This repository contains a source-faithful AI knowledge base for generating and maintaining Daf PHP applications.

## Scope
This knowledge is designed so an AI can:
1. Build new Daf web apps and APIs.
2. Extend/fix existing Daf projects safely.
3. Explain Daf architecture without hallucinating non-existent APIs.
4. Avoid falling back to generic plain-PHP architecture when Daf is requested.

## Critical Boundaries
- Framework built-ins come from runtime packages: `DafCore`, `DafDb`, `DafGlobals`.
- `DafWebsite` is a reference application built with Daf.
  - Use it for patterns.
  - Do not present its app-specific classes as framework built-ins.

## Source Priority
1. `Daf/` CLI source and generators
2. `DafPhpFramwork/` framework source code
3. `DafWebsite/` real usage patterns
4. Existing docs

Code wins when conflicts exist.

## Knowledge Files
- [00-index](/Users/doronazulay/dev/AI/DafDocs/ai-knowledge/00-index.md)
- [01-daf-overview](/Users/doronazulay/dev/AI/DafDocs/ai-knowledge/01-daf-overview.md)
- [02-cli-reference](/Users/doronazulay/dev/AI/DafDocs/ai-knowledge/02-cli-reference.md)
- [03-project-templates](/Users/doronazulay/dev/AI/DafDocs/ai-knowledge/03-project-templates.md)
- [04-project-structure](/Users/doronazulay/dev/AI/DafDocs/ai-knowledge/04-project-structure.md)
- [05-pages-components](/Users/doronazulay/dev/AI/DafDocs/ai-knowledge/05-pages-components.md)
- [06-routing-controllers](/Users/doronazulay/dev/AI/DafDocs/ai-knowledge/06-routing-controllers.md)
- [07-database](/Users/doronazulay/dev/AI/DafDocs/ai-knowledge/07-database.md)
- [08-framework-api](/Users/doronazulay/dev/AI/DafDocs/ai-knowledge/08-framework-api.md)
- [09-best-practices](/Users/doronazulay/dev/AI/DafDocs/ai-knowledge/09-best-practices.md)
- [10-anti-patterns](/Users/doronazulay/dev/AI/DafDocs/ai-knowledge/10-anti-patterns.md)
- [11-ai-generation-rules](/Users/doronazulay/dev/AI/DafDocs/ai-knowledge/11-ai-generation-rules.md)
- [12-few-shot-examples](/Users/doronazulay/dev/AI/DafDocs/ai-knowledge/12-few-shot-examples.md)
- [13-daf-architectural-decision-model](/Users/doronazulay/dev/AI/DafDocs/ai-knowledge/13-daf-architectural-decision-model.md)

## Recommended AI Read Order
1. `13-daf-architectural-decision-model.md`
2. `11-ai-generation-rules.md`
3. `02-cli-reference.md`
4. `05-pages-components.md`
5. `06-routing-controllers.md`
6. `07-database.md`
7. `10-anti-patterns.md`
8. `12-few-shot-examples.md`

## Language
User prompts may be Hebrew or English. Code generation remains Daf/PHP-native and repository-faithful.
