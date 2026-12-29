---
name: how
description: "Use for \"how does X work\", code walkthroughs before changing something, and placement / ownership / layering questions (\"where should this live\", \"which package owns this\", \"is this the right layer\"). Explains subsystem architecture, runtime flow, onboarding mental models. Use why for motivation."
disable-model-invocation: true
---

# How

In Claude Code, read [the Claude Code adapter](../../docs/harness/claude-code.md) once per session before you follow this skill. It maps the Cursor names in j-stack skills to Claude Code.

Explore the codebase to answer "how does X work?" questions.

If the scope is ambiguous, state your interpretation and explore. The user can redirect.

## 1. Explain

Trace the code yourself, without editing it. Write for a senior engineer who is new to this area. They should finish with a solid mental model, and be able to start working in the code confidently.

## 2. Split a wide question

When the question spans several subsystems that can be traced separately, spawn one `readonly: true` subagent per subsystem. Give each the user's question, its subsystem, and the audience above. Combine their findings into one explanation in your own words.
