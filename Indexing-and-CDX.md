# Indexing and CDX

Indexing discovers archived captures and stores their metadata in the project database. It does **not** require downloading each page.

## Current strategy

The current v1.0.2 release uses coverage-aware, resumable indexing:

- sparse/unknown broad ranges begin with a data-bearing resumable request;
- demonstrably dense ranges may switch once to bounded parallel Timemap paging;
- existing saved checkpoints keep their existing layout;
- CDX and replay downloads use separate pacing clocks while sharing host-level 429/503 recovery.

This is designed to avoid thousands of unnecessary empty/pagination requests while still using bounded parallelism when a range is genuinely dense.

## Collapse and snapshot identity

Archive Scout preserves archive `urlkey` data where needed and keeps date membership separate from query identity. Text collapse settings and follow-up media snapshot selection are not silently conflated.

Do not assume that selecting one media snapshot changes the primary text query collapse behavior.

## Index URLs only

**Index URLs only** stores capture metadata but does not download page bodies. It is useful for:

- estimating project size;
- building a chronological URL inventory;
- validating target/date/filter choices;
- preparing a later acquisition run.

Index-only projects can produce `all_indexed_urls.txt`, `summary.txt`, `errors.txt`, and `site_issues.txt` when those outputs are enabled.

## Resume behavior

Index queues and coverage/checkpoints are persistent. An interrupted index is not automatically considered complete. Resume continues the saved queue rather than reconstructing it from scratch.

## Rate limiting

Archive Scout deliberately bounds request starts and records host-wide recovery conditions. Increasing worker counts does not bypass pacing and should not be used as an attempt to overwhelm Wayback.

See [[Performance and Workers]] and [[Recovery and Project Safety]].