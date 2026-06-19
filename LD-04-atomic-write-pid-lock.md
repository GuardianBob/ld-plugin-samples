# LD-04 · Crash-Safe Atomic Write + PID-Aware Lock

> **Rank 4 of 6** — Living Docs (LD) sample pack · [← Cover](./LD-00-COVER.md)
> **Source:** `lib/atomic-write.mjs` (22 LOC) + the lock layer in `scripts/rebuild-index.mjs`

---

## What it is

`INDEX.md` and the hook cooldown state are written by multiple actors — the rebuild CLI, `add-shard`, `archive-old`, and the opencode plugin — sometimes concurrently. Two guarantees make that safe:

1. **Atomic writes.** A file is written to a unique temp path and then `rename`d over the target — so a reader never sees a half-written file, even if the process is killed mid-write.
2. **A PID-aware lock.** Before a rebuild mutates `INDEX.md`, it acquires an exclusive lock file that records the owning PID. A *stale* lock (owner is dead) is safely stolen; a *live* lock is refused with a distinct exit code.

Both are tiny, dependency-free, and explicitly cross-platform.

---

## Business impact

- **No corrupt index, ever.** Rename-over-target is atomic on POSIX (`rename(2)`) and modern Windows NTFS (`MoveFileEx` with replace). A crash leaves either the old file or the new file — never a truncated hybrid.
- **Concurrent agents don't clobber each other.** A second rebuild can't interleave writes with a first; it's told to wait (`exit 3`) rather than racing.
- **Crashes self-heal.** A process that dies holding the lock doesn't wedge the repo — the next run detects the dead PID and reclaims the lock automatically.
- **Zero dependencies.** Pure `node:fs`. Nothing to audit, nothing to update.

---

## How it works

### 1. Atomic write: unique temp + rename, with cleanup on failure

The temp name mixes PID, timestamp, and randomness so two writers can't collide on the scratch file. On any error the temp file is best-effort unlinked so failures don't litter:

```js
export function atomicWrite(targetPath, contents) {
  if (typeof targetPath !== 'string' || targetPath.length === 0) {
    throw new TypeError('atomicWrite: targetPath must be a non-empty string');
  }
  const tempPath =
    `${targetPath}.tmp.${process.pid}.${Date.now()}.${Math.random().toString(36).slice(2, 8)}`;
  try {
    fs.writeFileSync(tempPath, contents, { encoding: 'utf8' });
    fs.renameSync(tempPath, targetPath);                   // the atomic step
  } catch (err) {
    try { fs.unlinkSync(tempPath); } catch { /* best-effort cleanup */ }
    throw err;
  }
}

export function atomicWriteJson(targetPath, obj) {
  atomicWrite(targetPath, JSON.stringify(obj, null, 2) + '\n');
}
```

### 2. Liveness probe: signal 0, with the EPERM subtlety

The lock owner's PID is checked with the classic `kill(pid, 0)` existence probe. The non-obvious correctness detail: `EPERM` means *the process exists but belongs to another user* — which still counts as **alive**, not dead:

```js
function isPidAlive(pid) {
  if (!Number.isFinite(pid) || pid <= 0) return false;
  try {
    process.kill(pid, 0);                                  // signal 0 = existence check
    return true;
  } catch (err) {
    if (err.code === 'EPERM') return true;                 // exists, just not ours → still alive
    return false;                                          // ESRCH → no such process
  }
}
```

### 3. Acquire: exclusive create, then a deliberate stale/live decision

The happy path is a single atomic `open(..., 'wx')` (fails if the file exists). If it *does* exist, the code reads the owner PID and makes an explicit choice: refuse a live owner, but overwrite a stale or self-owned lock:

```js
export function acquireLock(lockPath, { steal = false } = {}) {
  const myPid = process.pid;
  const payload = `${myPid}__${new Date().toISOString()}`;
  try {
    const fd = fs.openSync(lockPath, 'wx');                // exclusive create
    fs.writeSync(fd, payload); fs.closeSync(fd);
    return { acquired: true, stolen: false };
  } catch (err) {
    if (err.code !== 'EEXIST') throw err;                  // unexpected FS error → surface it
  }

  const existing = readLock(lockPath);
  if (existing && existing.pid && isPidAlive(existing.pid) && existing.pid !== myPid && !steal) {
    const e = new Error('rebuild lock held by live PID ' + existing.pid + ' (' + lockPath + ')');
    e.code = 'ELOCKED'; throw e;                           // CLI maps this to exit 3
  }
  atomicWrite(lockPath, payload);                          // stale / self / --steal-lock
  return { acquired: true, stolen: true };
}
```

### 4. Release only your own lock, and always release

`releaseLock` refuses to delete a lock it doesn't own (so a stolen-from process can't later delete the new owner's lock), and the rebuild wraps the whole critical section in `try/finally` so the lock is freed even on a build error:

```js
export function releaseLock(lockPath) {
  try {
    const existing = readLock(lockPath);
    if (existing && existing.pid === process.pid) fs.unlinkSync(lockPath);
  } catch { /* best-effort */ }
}

// rebuild-index.mjs
acquireLock(lockPath, { steal: stealLock });
try {
  const built = buildIndex({ /* … */ });
  atomicWrite(path.join(livingDocsDir, 'INDEX.md'), built.markdown);
} finally {
  releaseLock(lockPath);                                   // released even if buildIndex throws
}
```

### 5. The lock state maps to honest exit codes

A blocked rebuild is *not* an error to be retried blindly — the CLI gives it its own code and an actionable hint:

```
Exit 0  Success.
Exit 2  Malformed shard / schema validation failure / invalid INDEX.
Exit 3  Lock held by a LIVE process; refused.  (hint: wait, or pass --steal-lock)
```

---

## Benefits at a glance

| Benefit | Mechanism |
|---------|-----------|
| Readers never see a torn file | temp-file write + atomic `rename` |
| Cross-platform atomicity | `rename(2)` (POSIX) / `MoveFileEx` (NTFS) |
| Concurrent rebuilds serialized | exclusive `open('wx')` lock |
| Crashes don't wedge the repo | stale-PID detection reclaims the lock |
| Correct under multi-user | `EPERM` treated as "alive" |
| Lock can't be deleted by the wrong owner | `releaseLock` checks PID; `finally` guarantees release |

---

## Where it lives

- `lib/atomic-write.mjs` → `atomicWrite`, `atomicWriteJson`.
- `scripts/rebuild-index.mjs` → `isPidAlive`, `readLock`, `acquireLock`, `releaseLock`, and the `try/finally` critical section. Exported so `add-shard` and `archive-old` reuse the exact same lock discipline.
