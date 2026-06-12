# pydantic-consistency

[![skills.sh](https://skills.sh/b/guidogl/pydantic-consistency)](https://skills.sh/guidogl/pydantic-consistency)
[![License](https://img.shields.io/badge/License-Apache%202.0-green.svg)](./LICENSE.txt)
[![Agent Skills Spec](https://img.shields.io/badge/Agent%20Skills-Specification-blue)](https://agentskills.io)
[![Pydantic](https://img.shields.io/badge/Pydantic-v2-E92063?logo=pydantic&logoColor=white)](https://docs.pydantic.dev)

An agent skill that makes generated pydantic code consistent: one canonical, modern idiom set
instead of a mix of legacy and current APIs.

## What it does

Pydantic v2 is stable, but training data is saturated with v1 patterns, so generated code mixes `@validator` with `field_validator`, `.dict()` with `model_dump()`, and `class Config` with `ConfigDict`. This skill pins the v2-only idiom set and catalogs the semantic traps (Optional defaults, mutable defaults, coercion modes) that silently change behavior.

## Install

**skills.sh**

```bash
npx skills add guidogl/pydantic-consistency
```

**Claude Code plugin marketplace**

```
/plugin marketplace add guidogl/pydantic-consistency
```

## Contents

- `SKILL.md` — the skill instructions: canonical idioms, pitfalls, version notes, workflow.
- `references/pydantic-patterns.md` — deep reference: legacy→modern migration map and
  expanded per-topic patterns, gotchas, and code examples.

## License

Apache-2.0 — see [`LICENSE.txt`](./LICENSE.txt).
