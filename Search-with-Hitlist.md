# Search with Hitlist

**Search with Hitlist** is a fast literal search over the project's capture inventory and available local textual bodies. It is especially useful after **Index and download only (no scanning)**.

## What Hitlist searches

For every capture, Hitlist checks:

1. the indexed original URL;
2. locally available textual response bytes;
3. when needed, a rendered-text/link fallback for HTML-like material so tag-split phrases are not silently missed.

It records where each literal was found (`url`, `source`, and/or rendered fallback) and counts occurrences.

## What it does not do

Hitlist does not perform the full deterministic scoring/enrichment pipeline. It does not replace a scored keyword scan when you need weights, required/excluded rules, proximity scoring, report enrichment, or AI relevance review.

## Coverage accounting

The summary explicitly distinguishes:

- indexed URLs checked;
- local capture contents checked;
- intentionally discarded bodies;
- missing/unreadable bodies;
- non-text exclusions;
- partial/incomplete bodies;
- matching captures.

This prevents a fast search from presenting unavailable content as if it had been searched.

## Output

Each Hitlist run creates its own report folder under `reports/`, containing at least:

```text
matches.csv
summary.txt
```

The run state is persisted so interrupted Hitlist work can be resumed/checkpointed.

## When to use it

Hitlist is a strong choice for:

- searching a very large downloaded corpus for a new name/filename;
- trying many simple literal leads without creating full scan runs;
- checking whether an indexed URL itself contains a term;
- acquisition-first research where keyword sets were intentionally omitted.

For scored research, see [[Keyword Sets and Scanning]].