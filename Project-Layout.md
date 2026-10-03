# Project Layout

Archive Scout uses the project folder as a durable research workspace. Exact contents can vary by operation, but the important areas are stable.

## Core database

```text
archive_scout.sqlite3
```

SQLite is the project manifest/state engine. It tracks captures, download/recovery state, scans, matches, reviews, errors, media state, research structures, and operation history.

Do not edit the database manually unless you are intentionally developing/debugging Archive Scout and have a backup.

## Captures

New retained text captures normally live under:

```text
captures/YYYY/MM/
```

The raw response bytes are retained in URL-derived `.txt` files. Existing legacy paths remain usable.

## Media

```text
media/images/
media/videos/
```

The directories are intentionally flat below the two media categories.

## Reports

```text
reports/
```

Standard text/index/error/media/analysis reports live here. Hitlist runs use their own subfolders such as `reports/hitlist_<id>/`.

## Backups

```text
backups/
```

Project backup/repair/migration workflows may create safety copies here.

## Configuration

`project.json` describes project configuration. API credentials must not be stored there.

## What not to delete casually

Avoid manually deleting:

- the SQLite database;
- pending/partial download state;
- capture files referenced by SQLite;
- backup files you may need for recovery;
- media files still referenced by project records.

Use Archive Scout's built-in compaction, integrity, repair, merge, and backup workflows instead.