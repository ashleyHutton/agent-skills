---
name: tighten
description: Simplify the current implementation and remove redundant specs using BB child threads. Use when the user invokes /tighten or asks to spin up child threads to clean up, simplify, or tighten the implementation or specs.
---

Spawn child threads with `bb thread spawn --parent-self`, in this thread's environment so they share its files. Run them one after the other.

1. Simplify the implementation on this branch without losing any functionality, following `~/agent-instructions/code-style.md`.
2. Remove specs that are redundant or test things that no longer need testing.

Then check their diffs, run specs and lint, and report what was removed. Don't commit or push.
