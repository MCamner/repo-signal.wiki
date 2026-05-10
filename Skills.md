# Skills

repo-signal ships with built-in skills for structured reasoning workflows.

Skills live in `skills/` and can be routed via `tools/skill_router.py`.

## Built-in skills

### release-readiness

Validates whether a repo is ready for release.

```text
skills/release-readiness/SKILL.md
```

Checks: git status, tests, doctor output, README score, CHANGELOG entry.

### repo-aware

Context-aware repo analysis for AI prompts.

```text
skills/repo-aware/SKILL.md
```

Builds priority context from the repo for structured reasoning.

### repo-product-auditor

Full product audit of a GitHub repo.

```text
skills/repo-product-auditor/SKILL.md
```

Includes README audit, positioning scoring, and hero template generation.

### terminal-ui-polisher

Reviews and scores terminal UI quality.

```text
skills/terminal-ui-polisher/SKILL.md
```

Covers spacing, colors, separator lines, menu layout, and UX patterns.

## Create a custom skill

```bash
repo-signal skill new <name>
```

## Export skills as AI context

```bash
repo-signal export-codex
```
