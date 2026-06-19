# Living Docs (LD) — Engineering Sample Pack

**Project:** *@GuardianBob/living-docs — Sharded living documentation for AI coding agents*
**Type:** Installable Node.js plugin (npm + git-URL distribution) that gives any repo a hook-driven, sharded documentation system
**Stack:** Pure Node.js (ESM, Node ≥ 18) · `.mjs` only, zero TypeScript · 3 approved runtime deps (`ajv`, `ajv-formats`, `js-yaml`) · ~1,500 LOC across 6 `lib/` modules + 10 CLI binaries + 1 opencode plugin · 274-test Vitest suite (Windows + Linux CI)
**Audience:** Technical reviewers

---

## What the tool does (one paragraph)

Long-running AI coding sessions accumulate state in monolithic context files — `MEMORY.md`, `STATUS_SUMMARY.md`, `GIT_COMMITS.md`, `ADVENTURES_IN_CODING.md` — that grow from a few hundred lines into ten-thousand-line walls no agent (and no human) can usefully read. Worse, the obligation *"did you update the docs after that task?"* lives only as prose inside an agent prompt — trivially lost under context pressure, sub-agent handoff, or compaction. Living Docs replaces both failures. The four monoliths become a sharded `.living_docs/` directory: one frontmatter-validated markdown **shard** per task per bucket (`memory/`, `git-commits/`, `adventures/chapters/`), a singleton `status/`, and a **regenerable `INDEX.md`** that materializes current state. Three loader **hooks** (PostToolUse, Stop, UserPromptSubmit) gently nudge the agent — *info, never block* — when shards look stale, when a task is left open at turn-end, or when the user types "resume / what's next." The contract is: **agents read INDEX first, write shards after, run rebuild last** — and the plugin enforces the second half deterministically so the first half stays useful.

---

## The ranked five (plus a tie)

Each feature below links to its own deep-dive with trimmed, real code excerpts and explanation. Ranking blends **business impact** (what it saves / de-risks) with **technical sophistication** (how non-trivial the implementation is).

| Rank | Feature | Why it matters | Deep-dive |
|------|---------|----------------|-----------|
| **1** | **Hook-driven enforcement** | The headline thesis: the "remember to update the docs" obligation moves out of fragile agent prose into deterministic, in-process opencode hooks. Lazy-init (`<1ms`, zero startup I/O), session-cached discovery, output-mutation injection, and a hard never-throws boundary. Solves "the agent forgets" with code that fires whether the agent remembers or not. | [LD-01](./LD-01-hook-driven-enforcement.md) |
| **2** | **Sharded shards → regenerated INDEX** | Kills the 10k-line monolith. N tiny per-task shards are scanned, validated, and folded into a single materialized `INDEX.md` with a derived `next_task_id`, newest-first recent list, capped follow-ups, and per-bucket counts — the one cheap file an agent reads to reconstruct project state. | [LD-02](./LD-02-sharded-index-rebuild.md) |
| **3** | **Monolith migration with cross-source correlation** | The adoption on-ramp: a one-time importer that parses four legacy monoliths and **joins them by task ID** into unified shards — inventing stable placeholders for orphan entries, preserving originals, and offering `--dry-run` plus a true `--rollback`. Turns "we can't migrate our history" into one safe, reversible command. | [LD-03](./LD-03-monolith-migration-correlation.md) |
| **4** | **Crash-safe atomic write + PID-aware lock** | The data-integrity backbone. Every write is temp-file-plus-rename atomic; every rebuild takes a liveness-probed lock that detects and steals *stale* locks (dead PID) but refuses *live* ones — cross-platform, with a `finally`-guaranteed release. Concurrent agents and crashes never corrupt the index. | [LD-04](./LD-04-atomic-write-pid-lock.md) |
| **5** | **Validate-all-or-abort schema gate** | The trust anchor. Every shard is parsed and AJV-validated against a JSON Schema before it can enter `INDEX.md`; one malformed shard aborts the whole rebuild with `exit 2`. A per-instance compiled-validator cache keeps it fast. The index is never partially true. | [LD-05](./LD-05-validate-all-or-abort-schema-gate.md) |
| **5 (tie)** | **Idempotent config installer** | "Boring but hard," done right. A pure `planInstall` step performs JSON surgery on the user's `opencode.json` — registering the plugin while **preserving every sibling key**, emitting a correct Windows `file:///` URL, supporting `--dry-run`, and writing atomically. Re-runnable forever; never clobbers user config. | [LD-06](./LD-06-idempotent-config-installer.md) |

> **On the tie:** LD-05 and LD-06 are co-ranked at #5 — both are "quiet" robustness features at opposite ends of the pipeline. One guarantees the data going *in* is well-formed (schema gate); the other guarantees the config it writes *out* is non-destructive (idempotent installer). They are best read as a pair.

---

## How to read this pack

- Every deep-dive follows the same shape: **what it is → business impact → how it works (trimmed real code) → benefits → where it lives**.
- Code excerpts are **real and unmodified except for elision** (`// …`) to keep each sample focused. Source file + line references are given so a reviewer can open the original.
- Cross-cutting design discipline visible throughout: a *pure-lib invariant* (`lib/` modules never `process.exit`, never throw from hooks, no side effects on import), *validate-all-or-abort*, *single source of truth* (`INDEX.md` is always derived, never hand-edited), *cross-platform-by-default* (`path.join` only; junctions on win32), and *injectable seams* (`now`, `directory`, schema dirs) for deterministic tests.

| File | Feature |
|------|---------|
| [LD-01](./LD-01-hook-driven-enforcement.md) | Hook-driven enforcement |
| [LD-02](./LD-02-sharded-index-rebuild.md) | Sharded shards → regenerated INDEX |
| [LD-03](./LD-03-monolith-migration-correlation.md) | Monolith migration with cross-source correlation |
| [LD-04](./LD-04-atomic-write-pid-lock.md) | Crash-safe atomic write + PID-aware lock |
| [LD-05](./LD-05-validate-all-or-abort-schema-gate.md) | Validate-all-or-abort schema gate |
| [LD-06](./LD-06-idempotent-config-installer.md) | Idempotent config installer |
