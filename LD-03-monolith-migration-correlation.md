# LD-03 · Monolith Migration with Cross-Source Correlation

> **Rank 3 of 6** — Living Docs (LD) sample pack · [← Cover](./LD-00-COVER.md)
> **Source:** `scripts/migrate-from-monolith.mjs` (708 LOC) — `correlate`, `performMigration`, `performRollback`

---

## What it is

A system is only adoptable if existing users can bring their history. This is the one-time importer that reads the four legacy monoliths — `MEMORY.md`, `ADVENTURES_IN_CODING.md`, `GIT_COMMITS.md`, `STATUS_SUMMARY.md` — parses each into structured records, and **correlates them by task ID** into unified per-task shards. The clever core is the join: a memory note, a git commit, and an adventure chapter that all describe `T-007` are stitched together, while orphan records that carry no ID are assigned deterministic placeholders and flagged for human review.

It is intentionally conservative: sources are **copied** to `_archive/` (never deleted), the run supports `--dry-run`, and a true `--rollback=<timestamp>` reverses it.

---

## Business impact

- **Removes the biggest adoption blocker.** "We have two years of history in MEMORY.md" stops being a reason not to migrate — it becomes one reversible command.
- **Per-source independence.** Any subset of the four files may be present; missing ones are skipped and noted, so partial histories migrate cleanly.
- **Reversible by design.** `--dry-run` previews every planned write; `--rollback` restores the archived originals and removes `.living_docs/`. Migration is a safe experiment, not a leap.
- **Nothing is silently lost.** Orphan records (no task ID) get a stable `??-NNN` placeholder and an explicit note in the migration report rather than being dropped or merged by guesswork.

---

## How it works

### 1. The correlation join — one Map keyed by task ID

Each parser yields plain records; `correlate` folds all three streams into a single `Map<taskId, { memory, commit, chapter, notes }>`. The `ensure` helper is the upsert primitive. Records lacking a real `T-NNN` ID get a monotonic placeholder *and* a breadcrumb explaining why:

```js
export function correlate({ memories, chapters, commits }) {
  const tasks = new Map();
  let placeholderCounter = 1;
  function ensure(taskId) {
    if (!tasks.has(taskId))
      tasks.set(taskId, { taskId, memory: null, commit: null, chapter: null, notes: [] });
    return tasks.get(taskId);
  }

  for (const m of memories) {
    const id = m.taskId ?? `??-${String(placeholderCounter++).padStart(3, '0')}`;
    if (!m.taskId) ensure(id).notes.push(`memory entry "${m.title}" had no task_id; placeholder ${id} assigned`);
    ensure(id).memory = m;
  }
  for (const c of commits) {
    const id = c.taskId ?? `??-${String(placeholderCounter++).padStart(3, '0')}`;
    if (!c.taskId) ensure(id).notes.push(`commit "${c.subject}" had no task_id; placeholder ${id} assigned`);
    ensure(id).commit = c;
  }
  for (const ch of chapters) {
    let id = ch.taskId;
    if (!id || !/^T-\d+$/.test(id)) {                       // chapters fall back to their chapter number
      id = padTaskId(ch.chapter);
      ensure(id).notes.push(`chapter ${ch.chapter} (${ch.title}): task_id inferred from chapter number`);
    }
    ensure(id).chapter = ch;
  }

  const unmatched = [...tasks.values()].filter(t => t.taskId.startsWith('??-')).length;
  return { tasks, total: tasks.size, unmatched };
}
```

The three sources are deliberately treated differently — chapters can *infer* an ID from their ordinal number, whereas memories and commits cannot, so they get placeholders. The `unmatched` count surfaces straight into the report as a data-quality signal.

### 2. Heuristic parsers, documented as heuristics

Each monolith is split on its real-world heading conventions, and the imperfection is recorded rather than hidden:

```js
// parseMemory   → split on "## T-NNN" / "## Task T-NNN" / "## YYYY-MM-DD" / "## <title>";
//                 extract task_id (/T-\d+/), date (YYYY-MM-DD), title.
// parseAdventures → split on "## Chapter N: Title".
// parseCommits  → split on "commit <sha>" (git log) OR fall back to "## " headings.
```

### 3. Guard rails before any write

`performMigration` refuses to run into a populated `.living_docs/` without `--force`, and refuses to run at all if no sources exist — each with a distinct, catchable error code:

```js
export function performMigration({ root, flags }) {
  const livingDocsDir = process.env.LIVING_DOCS_DIR || path.join(root, '.living_docs');
  const present = detectPresent(resolveSourcePaths(root, flags));
  if (Object.values(present).filter(Boolean).length === 0) {
    const err = new Error('No legacy source files found at repo root. Nothing to migrate.');
    err.code = 'NO_SOURCES'; throw err;
  }
  if (shardsExist(livingDocsDir) && !flags.force) {
    const err = new Error(`.living_docs/ already contains shards at ${livingDocsDir}. Use --force to override.`);
    err.code = 'EXISTS'; throw err;
  }
  // … parse → correlate → plan writes → (dry-run stops here) → archive sources → write shards → rebuild INDEX
}
```

The originals are timestamped and preserved before anything is written:

```js
const timestamp  = tsStamp(new Date(startedAt));
const archiveDir = path.join(root, '_archive', `pre-migration-${timestamp}`);
// each present source is copySource(srcPath, archiveDir) — copied, not moved
```

### 4. A real rollback, not just a dry-run

Because the originals were archived under a timestamped folder, rollback is a clean inverse: restore each archived file to root, then delete the generated `.living_docs/`:

```js
export function performRollback({ root, timestamp }) {
  const archiveDir = path.join(root, '_archive', `pre-migration-${timestamp}`);
  if (!fs.existsSync(archiveDir)) {
    const err = new Error(`Rollback archive not found: ${archiveDir}`);
    err.code = 'NO_ARCHIVE'; throw err;
  }
  const livingDocsDir = process.env.LIVING_DOCS_DIR || path.join(root, '.living_docs');
  let restored = 0;
  for (const f of fs.readdirSync(archiveDir)) {
    if (f === 'MIGRATION_REPORT.md') continue;             // keep the audit record
    const src = path.join(archiveDir, f);
    if (fs.statSync(src).isFile()) { fs.copyFileSync(src, path.join(root, f)); restored++; }
  }
  if (fs.existsSync(livingDocsDir)) fs.rmSync(livingDocsDir, { recursive: true, force: true });
  return { restored, archiveDir, livingDocsDir };
}
```

---

## The migration, end to end

```
MEMORY.md ─┐
GIT_COMMITS.md ─┤ parse(heuristic) ─► records ─► correlate() ─► Map<taskId, {mem,commit,chapter,notes}>
ADVENTURES.md ─┤                                                     │
STATUS.md ─────┘                                                     ▼
                              copy originals → _archive/pre-migration-<ts>/
                              write per-task shards  →  rebuild INDEX.md
                              emit MIGRATION_REPORT.md (total, unmatched, notes)
            ──  --rollback=<ts>  ◄──  restore archived files + rm .living_docs/  ──
```

---

## Benefits at a glance

| Benefit | Mechanism |
|---------|-----------|
| History migrates in one command | Three parsers + `correlate` join by task ID |
| Orphans are kept, not dropped | `??-NNN` placeholders + report notes |
| Safe to try | `--dry-run` previews every planned write |
| Truly reversible | timestamped `_archive/` + `performRollback` |
| Partial histories OK | per-source independence; missing sources noted |
| Originals never destroyed | `copyFileSync` to archive, not move |

---

## Where it lives

- `scripts/migrate-from-monolith.mjs` → `parseMemory` / `parseAdventures` / `parseCommits` / `parseStatus`, `correlate`, `buildMemoryShard` & siblings, `performMigration`, `performRollback`, `main`.
- Reuses `lib/validator.mjs` and `lib/index-builder.mjs` so migrated shards pass the same schema gate as hand-written ones ([LD-05](./LD-05-validate-all-or-abort-schema-gate.md)).
