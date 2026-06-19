# LD-06 · Idempotent Config Installer

> **Rank 5 of 6 (tie)** — Living Docs (LD) sample pack · [← Cover](./LD-00-COVER.md)
> **Source:** `scripts/install-opencode.mjs` (192 LOC)

---

## What it is

To load, the plugin must register itself in the user's `~/.config/opencode/opencode.json` — specifically by appending a `file://` URL to the `plugin: []` array (empirically the *only* discovery channel opencode honors; convention directories are ignored once that array exists). That file is **the user's**, full of unrelated keys (`mcp`, `model`, `provider`, …). The installer's whole job is to make one surgical addition without disturbing anything else, to be safe to run a hundred times, and to never leave the file in a broken state.

The design move that makes it reviewable: the entire decision is a **pure function** (`planInstall`) that takes the current file contents and returns an action — all I/O lives in a thin `main` around it.

---

## Business impact

- **Never destroys user config.** Sibling keys are preserved byte-for-byte; only the `plugin` array is touched. A user's carefully-tuned opencode setup survives install and uninstall.
- **Idempotent.** Re-running (e.g. on every `npm install`) is a clean `noop` once registered — no duplicate entries, no churn.
- **Preview before commit.** `--dry-run` prints the exact JSON that *would* be written, so a cautious user can inspect the change first.
- **Fails safe on a broken file.** If `opencode.json` is already invalid JSON, the installer refuses with a clear message instead of overwriting and worsening it.
- **Correct on Windows.** Emits a proper `file:///C:/…` URL with forward slashes and a drive letter — the format opencode actually requires — without pulling in a dependency.

---

## How it works

### 1. The decision is a pure, testable function

`planInstall` never touches disk. It returns one of four actions, so unit tests can assert behavior over every input shape (absent file, valid config, missing array, already-present, garbage) with plain strings:

```js
export function planInstall(existingRaw, entry) {
  if (existingRaw == null) {                                // file doesn't exist → create minimal config
    const next = { $schema: 'https://opencode.ai/config.json', plugin: [entry] };
    return { action: 'created', nextJson: JSON.stringify(next, null, 2) + '\n' };
  }
  let cfg;
  try { cfg = JSON.parse(existingRaw); }
  catch (e) {
    return { action: 'parse-error', errorMessage:
      `opencode.json is not valid JSON (${e.message}). Manual intervention required …` };
  }
  if (!cfg || typeof cfg !== 'object' || Array.isArray(cfg))
    return { action: 'parse-error', errorMessage: 'opencode.json must contain a JSON object at the root.' };

  if (!Array.isArray(cfg.plugin)) cfg.plugin = [];         // tolerate a missing array
  if (cfg.plugin.includes(entry)) return { action: 'noop' };   // idempotent

  cfg.plugin.push(entry);                                  // the one surgical change
  return { action: 'added', nextJson: JSON.stringify(cfg, null, 2) + '\n' };
}
```

Because it round-trips through `JSON.parse` → mutate one array → `JSON.stringify`, **every sibling key is preserved automatically** — there is no hand-rolled merge to get wrong.

### 2. Correct `file://` URLs without a dependency

`pathToFileURL` would work, but the project keeps zero deps for this path and builds the URL explicitly — getting the Windows triple-slash-plus-drive-letter shape right:

```js
function toFileUrl(absPath) {
  const norm = absPath.split(path.sep).join('/');
  if (process.platform === 'win32') {
    const stripped = norm.replace(/^[/\\]+/, '');
    return 'file:///' + stripped;                          // file:///C:/Users/.../index.mjs
  }
  return 'file://' + (norm.startsWith('/') ? norm : '/' + norm);
}
```

Home resolution is likewise platform-aware (`USERPROFILE` on win32, `HOME` elsewhere, `os.homedir()` fallback).

### 3. The thin imperative shell maps actions → effects → exit codes

`main` reads the file (treating `ENOENT` as "no file yet, not an error"), runs the pure planner, and dispatches. `--dry-run` short-circuits *before* any write; the real write is **atomic** and creates the parent directory if needed:

```js
const plan = planInstall(raw, entry);

if (plan.action === 'parse-error') { process.stderr.write(`[${SCRIPT_NAME}] ${plan.errorMessage}\n`); process.exit(1); }
if (plan.action === 'noop')        { process.stdout.write(`[${SCRIPT_NAME}] already registered …\n`);  process.exit(0); }

if (flags.dryRun) {                                         // preview, change nothing
  process.stdout.write(`[${SCRIPT_NAME}] --dry-run (action=${plan.action}) — would write:\n`);
  process.stdout.write(plan.nextJson);
  process.exit(0);
}

fs.mkdirSync(path.dirname(cfgPath), { recursive: true });
atomicWrite(cfgPath, plan.nextJson);                       // temp + rename (see LD-04)
```

`readIfExists` is the small but important detail that makes "first install" and "re-install" share one code path:

```js
function readIfExists(p) {
  try { return fs.readFileSync(p, 'utf8'); }
  catch (e) { if (e && e.code === 'ENOENT') return null; throw e; }   // missing ≠ failure
}
```

### 4. Symmetry: the uninstaller mirrors it and always exits 0

The matching `uninstall-opencode` removes only the plugin's own entry and is deliberately exit-0 even when there's nothing to do — so it's safe to wire into `npm uninstall` lifecycle without ever failing the removal.

---

## The action lattice

```
opencode.json state            planInstall →            effect
───────────────────            ──────────               ──────
absent                         created       atomicWrite minimal { $schema, plugin:[entry] }
valid, entry missing           added         JSON round-trip + push, atomicWrite
valid, entry present           noop          exit 0, write nothing
valid, plugin not an array     added         coerce to [], then push
invalid JSON                   parse-error   exit 1, refuse, tell the user
(--dry-run, any of the above)                print nextJson, exit 0, write nothing
```

---

## Benefits at a glance

| Benefit | Mechanism |
|---------|-----------|
| User config never clobbered | `JSON.parse` → mutate one array → `JSON.stringify` |
| Safe to run repeatedly | `includes(entry)` → `noop` |
| Inspectable before commit | `--dry-run` prints exact `nextJson` |
| Won't worsen a broken file | invalid JSON → `parse-error`, refuse |
| Correct Windows URL, no deps | explicit `file:///<drive>/…` builder |
| Crash-safe write | `atomicWrite` (see [LD-04](./LD-04-atomic-write-pid-lock.md)) |
| Fully unit-testable | pure `planInstall` separated from I/O |

---

## Where it lives

- `scripts/install-opencode.mjs` → `planInstall` (pure), `toFileUrl`, `configPath`, `readIfExists`, `main`.
- `scripts/uninstall-opencode.mjs` → the symmetric remover (always exits 0).
- `lib/atomic-write.mjs` → the atomic write used for the final commit.
