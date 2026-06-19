# LD-01 · Hook-Driven Enforcement

> **Rank 1 of 6** — Living Docs (LD) sample pack · [← Cover](./LD-00-COVER.md)
> **Source:** `plugin/opencode/index.mjs` (390 LOC, 4 hook subscriptions)

---

## What it is

The original design enforced "update the living docs after every task" with a 60-line **"MANDATORY — DO NOT SKIP"** block in an agent prompt. That phrasing is itself a tell: the design *knew* it would be skipped under context pressure, sub-agent handoff, or compaction. Mandatory-by-prose is enforced by hope.

This feature replaces hope with code. The opencode adapter registers **in-process hook handlers** that fire on real events — `tool.execute.after`, `experimental.chat.system.transform`, and `chat.message` — and inject nudges by *mutating the loader-supplied `output` object directly*. The hooks run from outside the agent's context window, so context compression can't erase them and a sub-agent can't forget them.

---

## Business impact

- **The "agent forgets" failure mode is structurally eliminated.** A `PostToolUse` probe fires after every `Write`/`Edit`/`Bash`, regardless of what the model is "thinking about."
- **Zero startup tax.** `Plugin()` returns in `<1ms` and performs **no I/O at all** — discovery is deferred to the first hook fire. This matters because opencode initializes plugins in parallel with MCP connection attempts; a slow plugin would visibly worsen launch time.
- **Info, never block.** Hooks only *append* suggestions; they never halt the agent or reject a turn. Adoption risk is near-zero — the worst case is an ignorable one-line note.
- **Silent when irrelevant.** In a repo without `.living_docs/`, every handler no-ops and emits nothing. The plugin is invisible until you opt in.

---

## How it works

### 1. Lazy-init: the entry function does zero I/O

The hard constraint (`<100ms`, no sync I/O, no network at startup) is met by returning the handler map immediately and capturing only the cwd:

```js
const LivingDocsPlugin = async (ctx /*, options */) => {
  // The directory opencode launched from — what we walk upward from later.
  const directory = (ctx && typeof ctx.directory === 'string') ? ctx.directory : null;

  return {
    'tool.execute.after':                async (input)         => { /* … */ },
    'experimental.chat.system.transform': async (input, output) => { /* … */ },
    'chat.message':                       async (input, output) => { /* … */ },
    event:                                async ()              => { /* reserved no-op */ },
  };
};
```

### 2. Discovery is found once, then cached for the session

The first hook fire walks up the tree to locate `.living_docs/` and reads `INDEX.md` frontmatter. The result is memoized per `sessionID` with a 60-second TTL — so a user who creates `.living_docs/` *mid-session* is picked up within a minute, but steady-state hooks pay no FS cost:

```js
const CACHE_TTL_MS = 60 * 1000;
let _livingDocsCache = null; // { sessionID, root, lastRead, indexFm }

function getCached(sessionID, directory, now) {
  if (_livingDocsCache &&
      _livingDocsCache.sessionID === sessionID &&
      (now - _livingDocsCache.lastRead) < CACHE_TTL_MS) {
    return _livingDocsCache;                       // hot path: no I/O
  }
  let root = null;
  try { root = findLivingDocsRoot(directory); } catch { root = null; }
  let indexFm = null;
  if (root) { try { indexFm = readIndexFrontmatter(root); } catch { indexFm = null; } }
  _livingDocsCache = { sessionID, root, lastRead: now, indexFm };
  return _livingDocsCache;
}
```

### 3. The nudge logic is pure and separately testable

The decision of *whether* to fire is factored out of the I/O handler into a pure function — so unit tests inject `now`, `indexFm`, and a tool name with no filesystem at all. Note the **cooldown** (don't nag more than once per 10 min) and **recency** (stay quiet if a shard was already written recently) guards:

```js
export function evaluatePostToolUse({ tool, livingDocsDir, indexFm, now }) {
  if (typeof tool !== 'string' || !TOOL_RE.test(tool)) return { fire: false };
  if (!livingDocsDir) return { fire: false };

  const state  = readState(path.join(livingDocsDir, '.hook-state.json'));
  const lastMs = parseTimestamp(state[COOLDOWN_KEY]?.last_fired);
  if (Number.isFinite(lastMs) && (now - lastMs) < COOLDOWN_MS) return { fire: false };

  const recentMs = mostRecentShardMs(indexFm);                       // newest shard date
  if (Number.isFinite(recentMs) && (now - recentMs) < SHARD_RECENCY_MS) return { fire: false };

  try {                                                              // persist cooldown, best-effort
    atomicWriteJson(path.join(livingDocsDir, '.hook-state.json'),
      { ...state, [COOLDOWN_KEY]: { last_fired: new Date(now).toISOString() } });
  } catch (e) { console.error(`[living-docs:opencode] cooldown write failed: ${e?.message}`); }

  return { fire: true, message: 'Code work detected (Write/Edit/Bash) but no recent shard. ' +
    'Consider running `living-docs-add` … before completing this turn.', /* … */ };
}
```

`TOOL_RE` matches both opencode's lowercase tool names *and* Claude-Code's, case-insensitively, so the same plugin keeps working if either surface adds tools later:

```js
const TOOL_RE = /^(write|edit|multiedit|bash|str_replace_based_edit_tool)$/i;
```

### 4. Injection is the *only* side channel — and it is bounded

The Stop-equivalent handler appends a stale-shard observation to `output.system` (a `string[]`); the resume handler synthesizes a text part into `output.parts`. Every handler is wrapped so **no throw can ever escape into opencode**:

```js
'experimental.chat.system.transform': async (input, output) => {
  try {
    if (!output || !Array.isArray(output.system)) return;
    const cache = getCached(input?.sessionID || '', directory, Date.now());
    if (!cache.root) return;
    const { suggestion } = evaluateStop({ livingDocsDir: cache.root, indexFm: cache.indexFm, now: Date.now() });
    if (suggestion) output.system.push(suggestion);          // mutate, never call back into APIs
  } catch (err) {
    console.error(`[living-docs:opencode] system.transform error: ${err?.message}`);
  }
},
```

The Stop check is genuinely useful, not noise — it flags three distinct conditions and labels each:

```js
if (activeTask)            issues.push({ letter: 'A', text: `Active task ${activeTask} still open. …` });
if (unmatched.length >= 3) issues.push({ letter: 'B', text: `Narrative debt: ${unmatched.length} tasks have no chapter. …` });
if (ageMs > STALE_INDEX_MS) issues.push({ letter: 'C', text: `INDEX.md is ${ageMin}m old. Run \`living-docs-rebuild\`. …` });
```

---

## Why this is the right architecture

```
        agent turn                         OUTSIDE the context window
  ┌───────────────────┐        ┌──────────────────────────────────────┐
  │ Write / Edit / Bash├──────► │ tool.execute.after  → cooldown probe │
  │ turn ends          ├──────► │ system.transform    → stale-shard A/B/C │
  │ user: "resume?"    ├──────► │ chat.message        → INDEX resume ctx │
  └───────────────────┘        └──────────────────────────────────────┘
        prose can be compressed away          hooks cannot
```

A prompt instruction is *data inside* the conversation — subject to truncation, compaction, and sub-agent context resets. A hook is *code outside* it. Moving the obligation across that boundary is the entire point.

---

## Benefits at a glance

| Benefit | Mechanism |
|---------|-----------|
| Obligation survives compaction & sub-agent handoff | Hooks fire from the loader, not the prompt |
| No launch-time penalty | `Plugin()` returns `<1ms`; zero startup I/O |
| No nag-spam | 10-min cooldown + shard-recency suppression |
| Can never break a session | Every handler `try/catch` → `console.error`, never throws |
| Invisible until opted in | Silent no-op when `.living_docs/` is absent |
| Forward-compatible tool matching | Case-insensitive regex over opencode + Claude-Code tool names |

---

## Where it lives

- `plugin/opencode/index.mjs` → the 4 hook subscriptions, the session discovery cache, and the three pure `evaluate*` deciders (exported for tests).
- `lib/index-reader.mjs` → `findLivingDocsRoot` (bounded upward walk, `LIVING_DOCS_DIR` override) and `readIndexFrontmatter` (never-throws frontmatter read).
- `lib/atomic-write.mjs` → `atomicWriteJson` used for the cooldown state file (see [LD-04](./LD-04-atomic-write-pid-lock.md)).
