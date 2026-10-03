# FAQ

## Does Archive Scout download everything in the Wayback Machine?

No. It indexes and acquires only the targets/date/filter scope you configure.

## Do I need keywords to download a site?

Not if you use **Index and download only (no scanning)**. That mode is designed for acquisition-first research and can be searched later with [[Search with Hitlist]].

## Can I change keywords without re-downloading everything?

Yes. Use a local rescan over retained captures, or Hitlist for simple literal searches.

## Can several keyword sets scan at once from the GUI?

The current GUI's **Use in next scan** choice is exclusive. Only the currently open checked set is submitted for the next GUI scan. Other sets remain saved.

## Is `Scanner workers = 32` always fastest?

No. 32 is the explicit upper bound for normal rescans, not a promise of best performance. Benchmark lower values. See [[Performance and Workers]].

## Why is a media file not in the text captures folder?

That is intentional. Binary payloads are classified separately and resolved through the media pipeline. A stale `text/html` header does not force binary media into `.txt` storage.

## Does media `earliest` mean text is automatically collapsed by URL?

No. Media snapshot selection is independent of the primary text query's collapse settings.

## Can I resume after Wayback rate limits me?

Yes. Archive Scout is designed to preserve pending queues and coordinated recovery state. Use **Resume interrupted work** after connectivity/availability recovers.

## Are AI API keys saved in the project?

No. Keys are session/environment/developer-secret inputs and are not supposed to be persisted in the project database/configuration/reports.

## Does AI decide whether a result is relevant?

AI relevance is a separate optional ranking/interpretation layer. Deterministic Archive Scout scores and human review status remain separate.

## What is schema 11?

It is the current persistent project database schema used by v1.0.2. Version 1.0.2 does not add a database migration.