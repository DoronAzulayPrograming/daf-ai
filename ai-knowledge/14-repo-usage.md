# Repository Usage

This repository is intended as an AI-facing knowledge base for the Daf PHP framework.

## ChatGPT

Provide the relevant knowledge files together with the local Daf source tree. Instruct ChatGPT to inspect the framework and examples before producing code, and to treat the numbered knowledge files as secondary guidance behind the source.

## Codex

Use this repository in the same workspace as the Daf source and application code. Codex should read `AGENTS.md`, inspect existing examples, and verify generated code against `DafCore`, `DafDb`, `DafGlobals`, and the numbered knowledge files.

## VS Code AI tools

Attach this repository as workspace context or reference material for Copilot Chat and similar tools. Prompt the tool to prefer source-backed patterns and use the knowledge files for terminology, constraints, and generation guardrails.
