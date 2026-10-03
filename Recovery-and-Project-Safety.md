# Recovery and Project Safety

Archive Scout is designed around long-running research jobs that may be interrupted by network failures, rate limits, shutdowns, or user pauses.

## Resume interrupted work

Use **Resume interrupted work** to continue the saved incomplete queue/operation. Archive Scout persists enough operation/index/download state that an interruption does not mean starting from zero.

Resume restores the interrupted combined/download-only operation mode and its saved configuration snapshot where required so a pending media phase is not skipped merely because the current UI settings changed afterward.

## Recovery on reopen

After an unclean shutdown, Archive Scout can return stale downloading records to pending, mark scans from the old process as interrupted, and close stale operation runs. A current live worker is not supposed to be marked crashed merely because another project connection is opened by the UI.

## Backups

**Create project backup** creates a consistent SQLite backup under the project's backup area. Migration and repair also use safety backups where appropriate.

## Integrity check

**Check project integrity** verifies saved files/database relationships without deleting project data.

## Repair

**Repair project and rebuild indexes** creates a safety backup, repairs stuck states/missing-file records, and rebuilds full-text indexes.

## Diagnostics

**Export diagnostic package** produces a sanitized bundle containing project settings/integrity information, recent errors, and network events. Credentials are not supposed to be included.

## Compaction

**Compact project storage** can reclaim verified redundant/regenerable data and use safe exact-byte copy-on-write deduplication where supported. It must not delete unique captures simply to save space.

## Migration

Persistent schema changes use forward migrations with backups. v1.0.2 uses schema **11** and does not introduce a new schema migration.

## Network deferrals are not project failure

A coordinated host pause/rate-limit condition can safely defer an operation while leaving queues resumable. See [[Troubleshooting and Site Issues]].