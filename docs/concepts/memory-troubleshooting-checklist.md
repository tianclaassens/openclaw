---
title: "Memory troubleshooting checklist"
summary: "Quick checks when the agent seems to forget despite memory"
read_when:
  - Debugging missing or inconsistent agent memory
  - Verifying bootstrap injection and memory tools
---

# Memory troubleshooting checklist

Use this when the model **said** it would remember something but later **does not** behave as if that memory exists.

## Files and workspace

- [ ] **Confirm the fact is on disk** — OpenClaw treats **Markdown files in the workspace** as the source of truth; verbal “I’ll remember” does not persist. Check `MEMORY.md` / `memory.md` and `memory/YYYY-MM-DD.md` under `agents.defaults.workspace` (default `~/.openclaw/workspace`).
- [ ] **Same workspace as the session** — If you use multiple agents, workspaces, or machines, memory may have been written somewhere else.
- [ ] **Correct filenames** — Long-term notes use `MEMORY.md` (preferred) or `memory.md`. Daily logs use `memory/YYYY-MM-DD.md`.

## What gets injected vs retrieved

- [ ] **`MEMORY.md` / `memory.md` bootstrap** — For normal (“full”) runs, these are **injected into the system prompt** when present (subject to size limits). If they are huge, **truncation** can hide older content; that looks like forgetting even though the file still exists on disk.
- [ ] **`memory/*.md` daily files** — These are **not** auto-injected; recall depends on the model calling **`memory_search` / `memory_get`**. If nothing pulls them in, the model may miss relevant notes.
- [ ] **Subagent or cron sessions** — Bootstrap is **filtered**; `MEMORY.md` is **not** injected the same way as a normal chat. Subagent runs also use a **smaller system prompt** (no Memory Recall section in the same form).

## Configuration and tools

- [ ] **Memory plugin enabled** — `plugins.slots.memory` must not be `"none"`; the default memory plugin supplies search tools.
- [ ] **`memory_search` actually works** — Vector search needs a working embedding setup (provider, API keys, or local model). If search is disabled or misconfigured, recall is weak or empty.
- [ ] **QMD scope (if you use `memory.backend = "qmd"`)** — Scope rules can **deny** search in some session types (e.g. groups vs DMs), which can look like “no memory” in those chats.

## Session lifecycle

- [ ] **Compaction** — Long chats lose raw transcript when compaction runs. Durable facts should live in **memory files** or be retrieved via tools; otherwise they can disappear with the compacted context.
- [ ] **Pre-compaction memory flush** — If enabled, a silent turn may remind the model to write; if the workspace is **read-only** in sandbox, flush is skipped.

## Policy vs behavior

- [ ] **Group / shared chats** — Docs and templates often say **not** to rely on private long-term memory in group contexts for **privacy**. Enforcement varies; **do not assume** `MEMORY.md` is never exposed in a group without checking your setup and QMD scope.

## Related docs

- [Memory](/concepts/memory)
- [System prompt](/concepts/system-prompt)
- [Session management + compaction](/reference/session-management-compaction)
