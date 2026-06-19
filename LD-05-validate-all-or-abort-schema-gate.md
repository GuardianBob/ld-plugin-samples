# LD-05 · Validate-All-or-Abort Schema Gate

> **Rank 5 of 6 (tie)** — Living Docs (LD) sample pack · [← Cover](./LD-00-COVER.md)
> **Source:** `lib/validator.mjs` (53 LOC) + `lib/shard-parser.mjs` (67 LOC)

---

## What it is

`INDEX.md` is only trustworthy if the shards behind it are well-formed. This is the gate that guarantees it: every shard is **parsed** (frontmatter split + YAML load) and then **schema-validated** with AJV against a per-bucket JSON Schema *before* it is allowed to influence the index. The validation contract is all-or-nothing — **one bad shard aborts the entire rebuild** with a precise error and `exit 2`. There is no "skip the broken one and carry on," because a silently-dropped shard is a silently-wrong index.

A per-instance compiled-validator cache keeps the strictness cheap.

---

## Business impact

- **The index is never *partially* true.** A reviewer (human or agent) can trust INDEX completely, because a rebuild that touched a malformed shard fails loudly instead of emitting a plausible-but-wrong summary.
- **Errors point at the exact file and the exact rule.** `allErrors: true` plus the filename means a contributor sees *what* failed and *where* — not "rebuild failed."
- **Fast despite being strict.** Schemas are compiled once and memoized; validating 200 shards doesn't recompile 200 times.
- **Robust to messy input.** The frontmatter parser distinguishes "no opening delimiter," "no closing delimiter," "bad YAML," and "YAML that isn't an object" — each with a stable error `code`, so callers can react precisely.

---

## How it works

### 1. Compile once, cache per instance

`createValidator` loads every `*.schema.json` in the schema dir, re-keys each to a short name (so lookups don't depend on `$id`), and memoizes compiled validators in a `Map`. A `KNOWN` allow-list prevents typo'd schema names from silently passing:

```js
const KNOWN = new Set(['memory', 'git-commit', 'adventure', 'status', 'index']);

export function createValidator(schemasDir) {
  const ajv = new Ajv({ allErrors: true, strict: false });
  addFormats(ajv);

  for (const entry of fs.readdirSync(schemasDir).filter(f => f.endsWith('.schema.json'))) {
    const name = entry.slice(0, -'.schema.json'.length);
    const schema = JSON.parse(fs.readFileSync(path.join(schemasDir, entry), 'utf8'));
    if (ajv.getSchema(name)) ajv.removeSchema(name);        // idempotent re-key by short name
    ajv.addSchema(schema, name);
  }

  const cache = new Map();
  function getCompiled(schemaName) {
    if (!KNOWN.has(schemaName)) throw new Error('Unknown schema name: ' + schemaName);
    if (cache.has(schemaName)) return cache.get(schemaName);
    const fn = ajv.getSchema(schemaName);
    if (!fn) throw new Error('Schema not loaded: ' + schemaName + ' (looked in ' + schemasDir + ')');
    cache.set(schemaName, fn);
    return fn;
  }

  function validateShard(shardData, schemaName) {
    const fn = getCompiled(schemaName);
    const ok = fn(shardData);
    return { ok: !!ok, errors: ok ? [] : (fn.errors || []) };   // structured AJV errors passed through
  }
  return { validateShard, validateIndex: (d) => validateShard(d, 'index') };
}
```

### 2. The frontmatter parser fails with *codes*, not just messages

`splitFrontmatter` handles both `\n` and `\r\n` line endings, loads YAML under the strict `JSON_SCHEMA` (no surprise type coercion), and rejects non-object frontmatter. Crucially, each failure mode carries a distinct `err.code`:

```js
export function splitFrontmatter(text) {
  if (typeof text !== 'string') throw new TypeError('splitFrontmatter: text must be a string');
  if (!OPEN_RE.test(text)) { const e = new Error('Shard missing opening --- delimiter'); e.code = 'NO_OPEN_DELIM'; throw e; }

  const afterOpen = text.replace(OPEN_RE, '');
  const match = SPLIT_RE.exec(afterOpen);
  if (!match) { const e = new Error('Shard missing closing --- delimiter'); e.code = 'NO_CLOSE_DELIM'; throw e; }

  let frontmatter;
  try {
    frontmatter = yaml.load(match[1], { schema: yaml.JSON_SCHEMA });
  } catch (err) {
    const w = new Error('Failed to parse shard frontmatter: ' + err.message);
    w.cause = err; w.code = 'YAML_PARSE_ERROR'; throw w;
  }
  if (frontmatter == null) frontmatter = {};
  if (typeof frontmatter !== 'object' || Array.isArray(frontmatter)) {
    const e = new Error('… expected a YAML mapping'); e.code = 'YAML_NOT_OBJECT'; throw e;
  }
  return { frontmatter, body: afterOpen.slice(match[0].length) };
}
```

### 3. `parseShard` re-throws with the offending filename attached

The low-level parser is pure (string in, structured error out). The file-aware wrapper translates each `code` into a message that names the file — so the eventual rebuild error is immediately actionable:

```js
export function parseShard(filePath) {
  const raw = fs.readFileSync(filePath, 'utf8');
  try {
    return { ...splitFrontmatter(raw), raw };
  } catch (err) {
    if (err.code === 'NO_OPEN_DELIM')  throw new Error('Shard missing opening --- delimiter: ' + filePath);
    if (err.code === 'NO_CLOSE_DELIM') throw new Error('Shard missing closing --- delimiter: ' + filePath);
    if (err.code === 'YAML_PARSE_ERROR' || err.code === 'YAML_NOT_OBJECT') {
      const causeMsg = err.cause ? err.cause.message : err.message;
      throw new Error('Failed to parse shard frontmatter: ' + filePath + ': ' + causeMsg);
    }
    throw err;
  }
}
```

### 4. The gate is enforced at the one place that matters

Inside `buildIndex` (see [LD-02](./LD-02-sharded-index-rebuild.md)), a failed validation is a **throw**, not a `continue`. There is no code path that admits an invalid shard into the index:

```js
const res = validator.validateShard(parsed.frontmatter, spec.schema);
if (!res.ok) {
  throw new Error('buildIndex: schema validation failed for ' + file +
    ' (' + spec.schema + '): ' + JSON.stringify(res.errors));   // → rebuild CLI exits 2
}
```

The CLI exposes a `--validate-only` mode that runs this exact gate **without writing** — a one-command "are all my shards well-formed?" check suitable for a pre-commit hook or CI step.

---

## Benefits at a glance

| Benefit | Mechanism |
|---------|-----------|
| INDEX is never partially valid | one invalid shard → `throw` → `exit 2` |
| Errors name the file and the rule | `parseShard` filename wrap + AJV `allErrors` |
| Strict but fast | compiled-validator `Map` cache |
| No silent type coercion | `yaml.load(..., { schema: JSON_SCHEMA })` |
| Precise caller reactions | stable `err.code` per failure mode |
| CI-friendly | `--validate-only` runs the gate with no write |

---

## Where it lives

- `lib/validator.mjs` → `createValidator`, `validateShard`, `validateIndex` (AJV + format support, compiled cache, `KNOWN` allow-list).
- `lib/shard-parser.mjs` → `splitFrontmatter` (coded errors, CRLF-safe) and `parseShard` (filename-attaching wrapper).
- Enforced from `lib/index-builder.mjs` and surfaced by `scripts/rebuild-index.mjs --validate-only`.
