# Daf AI

## Daf Ecosystem

Official framework source:
https://github.com/DoronAzulayPrograming/daf

Official Daf website:
https://daf.da-p.co.il

AI knowledge repository:
https://github.com/DoronAzulayPrograming/daf-ai

Current framework version:
1.2.0

This repository provides the AI knowledge base used to help AI systems generate correct Daf applications.

## What is Daf AI

Daf AI is a repository of source-aligned knowledge for the Daf PHP framework. It is intended to help AI systems such as ChatGPT, Codex, and editor assistants generate Daf code that matches the framework's real structure and APIs.

## Repository structure

- `ai-knowledge/` numbered framework knowledge files and workflow guides
- `examples/` minimal reference examples for AI inspection before code generation
- `prompts/` reusable prompt templates for common Daf tasks
- `DAF_AI_SYSTEM_PROMPT.md`, `DAF_AI_INSTRUCTIONS.md`, `DAF_AI_KNOWLEDGE.md` core AI guidance files
- `AGENTS.md` repository-specific operating rules for coding agents

## How AI should use this knowledge

AI systems should inspect actual Daf source code and local examples first, then use the knowledge files to confirm patterns, constraints, and terminology. Prompt templates in `prompts/` can be used as starting points for generation, auditing, and source alignment.

## Priority of code vs documentation

Source code is the primary authority. When documentation and implementation differ, prefer the Daf framework source code and existing working examples. Knowledge files should be treated as guidance that must remain aligned with the source.

## Framework vs Application patterns

This repository distinguishes between framework built-ins such as `DafCore`, `DafDb`, and `DafGlobals`, and application-level patterns shown in `DafWebsite`. AI should not treat application conventions as universal framework APIs unless the source confirms them.
