---
name: setup
description: Configure which models j-stack uses per role and at what reasoning budget. Detects your available models and writes an always-applied rule that overrides the skill defaults. Use for /j-stack:setup, "configure j-stack models", "j-stack budget", or changing j-stack's model choices.
---

# Setup

Read [the Claude Code adapter](../../docs/harness/claude-code.md) once per session before you follow this skill. It maps the Cursor names in j-stack skills to Claude Code.

Write `~/.claude/rules/pstack-models.md`, which sets the model and effort of each j-stack subagent role. Claude Code loads it into every new session. The rule does not change the main chat, which writes most of the code. The user sets that with `/model` and `/effort`.

## Steps

### 1. Detect available models

The available models are the `model` values in the `Agent` tool's schema, each with an effort from its `effort` values. Write one as `<model> <effort>`, such as `opus medium`. Two aliases are always valid: `inherit-parent` and `auto` both mean that the role runs on the main chat's model.

### 2. Load current state

The defaults are the rule shape in step 5. If the rule file exists, read it and treat its values as the current choices. Drop a line whose role is not in step 5.

A rule without the `# defaults: 3` line comes from an older setup, which wrote a line for every role. Its efforts and its budget were tuned for Opus 5.5, so ask for the budget again and recompute every effort. In a panel role, a last `inherit-parent` entry after a Fable and an Opus entry stood in for a Gemini runner, so drop it. Keep every other model the user chose, and tell them what you replaced.

### 3. Budget, map, and confirm

**(a) Ask for a budget** with these four options and exact labels, and name the current budget when the rule records one. With no rule, say that `medium` matches the defaults.

- `small — low effort`
- `medium — medium effort`
- `large — high effort`
- `unlimited — xhigh effort`

**(b) Apply it.** The labels name where the Opus roles land. Move every role's default effort along `low` < `medium` < `high` < `xhigh` < `max`: down one step for `small`, up one for `large`, up two for `unlimited`, and stop at either end. The Fable roles start at `high`, so they sit one step above the label. Keep any role the user changed to another model or alias, and move its effort the same way. Aliases have no effort.

**(c) Show the roles and confirm.** Show every role with its value, and list each line that step 2 dropped or replaced. Ask whether to accept the table or change specific roles. In a panel role (`arena runners`, `architect runners`, `interrogate reviewers`), one subagent runs per entry, so the list length sets the count and the cost. `arena cross-judge pool` is a list too, but at most one judge runs, on the first entry whose model differs from the main chat's.

### 4. Validate

Every model and effort you write must be in the `Agent` tool's schema. If one is not, stop and ask again.

### 5. Write the rule

The file keeps the pstack name, so a rule written before the fork was renamed still works. An installed copy of the original pstack reads the same file.

Overwrite the whole file, so a rerun gives the same result. Don't put these lines in `CLAUDE.md` or `AGENTS.md`. Shape:

```
# j-stack model configuration. One line per role. Delete a line to fall back to the skill default.
# `inherit-parent` or `auto` as a value: the role runs on the main chat's model (omit `model`).
# defaults: 3
# budget: medium (medium)
feature, refactoring: opus medium
bug-fix: opus medium
perf-issue: opus medium
hillclimb: opus medium
judgment and prose: opus medium
hardest tasks: fable high
reflect tooling: opus medium
reflect judgment, divergent, synthesizer: opus medium
arena runners: fable high, opus medium
arena cross-judge pool: fable high, opus medium
swarm workers: opus medium
architect runners: fable high, opus medium
interrogate reviewers: fable high, opus medium
```

### 6. Confirm

Tell the user the rule was written and that it applies to new sessions. Re-running this skill updates it.

### 7. Offer a verification skill (optional)

Check whether the project has a way to drive the real app for proof (a `verify-*` skill, or an existing harness). If not, offer once: "want a project-local verification skill, so agents can drive the app the way a user does and prove changes work? I can generate one with /create-verification-skill." On yes, invoke `/create-verification-skill` (resolves wherever j-stack is installed: workspace, user, or plugin). On no, move on without pushing.

### 8. Offer a formal verification skill (optional)

Check whether the project already has a formal verification skill (a project skill that runs a model checker, a proof, or another verifier against the code). If not, offer once: "want a formal verification skill, so agents can prove a key property of your code holds in every case in scope, not only the cases tests reach? I can generate one with /create-formal-verification-skill." On yes, invoke `/create-formal-verification-skill` (resolves wherever j-stack is installed: workspace, user, or plugin). On no, move on without pushing.
