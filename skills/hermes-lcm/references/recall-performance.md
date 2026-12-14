# Recall latency: exact scan vs binary prescreen

Load this when the semantic arm of `lcm_recall` / `lcm_grep(semantic)` reports `coverage: none`, `bounded`, or a timeout on a large corpus, or when recall latency needs to come down on a store of tens of thousands of chunks.

## Why the semantic arm dies on a big corpus

The exact chunk path reads the whole float32 matrix out of SQLite to score it: `4 * dim * N` bytes. At 67k chunks x 1024 dim that is ~277 MB per cold call, seconds of I/O. The recall budget (`recall_query_timeout_s`, default 8 s) is shared across every arm, so the semantic arm is the first casualty while FTS and summaries still look healthy. Symptom seen from the outside: `arms_run: [fts, summary]`, `coverage.chunk: none`, `timeout: true` — and the text arm still returns results, which makes it look like a quality problem rather than a budget problem.

Raising `LCM_RECALL_QUERY_TIMEOUT_S` restores the arm but only buys time; the cost is real.

## The built-in fix: binary (sign-bit) prescreen

Upstream already ships a two-stage KNN: stage 1 ranks the whole corpus by Hamming distance over packed sign bits (1 bit per dim, 128 bytes per 1024-dim vector), stage 2 rescores only the M = `knn_prescreen_multiplier * k` survivors with exact cosine. At 67k chunks that is 8.7 MB of bits instead of 277 MB of floats.

It is off by default. Enabling it needs no schema migration: the tables `lcm_chunk_binary(chunk_id, identity_hash, bits)` and `lcm_embedding_binary(embedded_id, identity_hash, bits)` are created by the schema unconditionally; rows are only written when the flag is on.

```
LCM_EMBEDDING_BINARY_PRESCREEN=1
LCM_KNN_PRESCREEN_MULTIPLIER=32      # default 4 -> M = 4k; 32 gives M = 32k
```

## Backfilling sign bits from vectors you already have

No embedding provider call is needed — the vectors are on disk, and sign bits survive normalization.

```python
arr = np.frombuffer(blob, dtype="<f4")
bits = np.packbits(arr >= 0, bitorder="big").tobytes()   # ceil(dim/8) bytes
```

**Verify the packing against the plugin's own `vector_store._pack_sign_bits` before writing anything** — on random vectors plus exact zeros plus odd dims (1, 7, 8, 9). A different bit order does not raise: the Hamming stage silently ranks garbage and stage 2 then rescues random survivors, which looks like a mysterious accuracy loss rather than a bug.

Full walk of the working script lives at `/opt/data/work/lcm_binary_backfill.py` on My-OS (`--db`, `--apply`, `--batch`; idempotent — selects only rows with no bits yet). 67 624 chunks + 115 summaries took 1.4 s and ~9 MB of writes.

## The completeness gate decides whether the flag does anything

`_binary_fully_synced()` requires `count(binary) == count(vectors)` **per identity_hash**. Flip the flag with a partial binary table and the code deliberately stays on the exact scan (reporting `bounded`), which reads as "the flag did nothing". Backfill every row of the active identity before restarting, and re-check the counts after.

## Measuring quality without fooling yourself

Never compare two KNN paths by id overlap. The corpus contains **exact duplicate vectors** (the same text re-embedded, cosine 1.0000, Hamming 0); ordering among ties is decided by `argpartition` and is arbitrary. An id-overlap metric measures tie-breaking and will report ~0.78 recall for a change that costs 0.02%.

Measure score mass instead:

```
mass = sum(returned top-k scores) / sum(true top-k scores)   # brute-force truth
worst_gap = max(true_scores[:k] - returned_scores[:k], clipped at 0)
```

Sweep the multiplier and read latency + mass together (67k corpus, k=50, 8 queries):

| multiplier | M | time | score mass |
|---|---|---|---|
| 4 (default) | 200 | 131 ms | 0.9989 |
| 16 | 800 | 221 ms | 0.9997 |
| 32 | 1600 | 298 ms | 0.9998 |
| 64 | 3200 | 438 ms | 1.0000 |

Exact scan on the same corpus: ~900 ms warm, 2.1 s cold. Multiplier 32 is the sane default for this size; remeasure when the corpus grows an order of magnitude (time scales with M, quality flattens past 16).

Read the vectors for truth from a **snapshot** (`sqlite3.Connection.backup()`), not the live DB.

## What the flag costs you

Every recall now reports `coverage: full_approx` on the vector arms and `degraded: true` with a reason string ("whole corpus reached via the binary prescreen, but top-k is approximate"). Results are not dropped or suppressed — the disclosure is honest and visible in the tool response. Do not report recall as "degraded" to the user without that nuance; do mention it when it could matter downstream (evidence pipelines that gate on coverage).

## Verifying the live config actually took effect

`/proc/<pid>/environ` of the gateway process is not readable from inside the container, so prove it three ways instead: the compose file server-side (`compose.one`) carries the env in both `hermes` and `hermes-serve`; both containers were recreated after the `compose.update`; and the behaviour itself changed — vector arms now report `full_approx` with no timeout at the default 8 s budget.

Once prescreen is on, the raised timeout is no longer needed: delete the `LCM_RECALL_QUERY_TIMEOUT_S` override and let the default apply again.

## "Both vector arms disabled" is often the install's ORIGINAL state, not a regression

`arms_run: ["fts"]` with `coverage: {summary: disabled, chunk: disabled}` can be produced by an
install that never had embeddings at all. Check the tables before blaming the upgrade or the
config:

```sql
SELECT name FROM sqlite_master WHERE type='table' ORDER BY 1;
-- corpus tables have NO lcm_ prefix: messages, summary_nodes
-- vector tables: lcm_embedding_profile / _meta / _vectors, lcm_chunk_vectors, lcm_chunk_meta
```

A store with `messages` but none of the `lcm_*vector*` tables never ran a backfill: the arms were
disabled before the bump and stay disabled after. Filtering on `name LIKE 'lcm%'` returns only
`lcm_lifecycle_state` / `lcm_migration_state` and makes an empty corpus look like a wiped one —
count `messages` to size it (~34k messages reads as a working store with FTS only).

Report it as the starting configuration and offer the enable path (provider + `LCM_EMBEDDINGS_ENABLED`
+ backfill) instead of listing it among post-upgrade defects.

## When NOT to enable it on another install

The prescreen pays for itself only when the exact path is the bottleneck. On a small store the whole point disappears: 58–92 MB `lcm.db` (order 5–10k chunks) scores the full matrix in single-digit milliseconds, so a 3x saving buys nothing while a dedicated restart still costs a deploy.

- The backfill is inert until the flag is on (bits are written to a separate table and no read path touches them), so it CAN be pre-staged safely — but do not spend a restart on it.
- Enable it later at a restart that is happening anyway for another reason.
- Triggers that mean the store has grown into the problem: a vector arm reports `bounded`/`none` or `timeout: true`; `lcm.db` passes ~1 GB; chunk vectors pass ~100k; or recall visibly stalls on the first call after a restart.
- Until then, leave the install alone — every extra recreate on a separate contour is a chance to catch an unrelated breakage for no measured gain.
