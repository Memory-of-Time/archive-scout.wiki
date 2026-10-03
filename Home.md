# Archive Scout Wiki

**Archive Scout 1.0.2** is a cross-platform research workspace for indexing, downloading, scanning, reviewing, reconstructing, and analyzing public captures from the Internet Archive's Wayback Machine. The desktop GUI and automation CLI use the same durable SQLite project engine. Current project schema: **11**.

This wiki documents the current v1.0.2 workflow. Version 1.0.2 keeps schema 11 and the v1.0.1 rate-limit/recovery behavior while improving cross-platform input outlines and making per-target settings remain effective through indexing, text acquisition, and scanning.

## Start here

- New user: [[Installation]] → [[Quick Start]]
- Understand what each run mode does: [[Operation Modes]]
- Configure targets and archive scope: [[Sites and Paths]]
- Learn keyword syntax and scanning: [[Keyword Sets and Scanning]]
- Search an already-downloaded project quickly: [[Search with Hitlist]]
- Download images/videos: [[Media]]
- Review matches and export results: [[Results and Review]] and [[Reports]]
- Recover or resume long projects: [[Recovery and Project Safety]]
- Tune a powerful workstation: [[Performance and Workers]]
- Automate Archive Scout: [[Automation CLI]]

## Typical workflow

1. Create or open a project folder.
2. Add a target site, URL prefix, or exact archived URL scope.
3. Set the archive date range and optional CDX parameters.
4. Create a keyword set and mark the one you want as **Use in next scan**.
5. Run **Index, download, scan, and report** — or use **Index and download only (no scanning)** for acquisition-first research.
6. Review matches in **Results and search**, or use **Search with Hitlist** for a fast literal search over indexed URLs and retained local captures.
7. Generate or regenerate selected reports.
8. Optionally run media discovery/downloads, archive analysis, Research Intelligence, or AI relevance review.

Archive Scout saves project state continuously enough for interrupted work to remain inspectable and resumable. A partial project is not treated as disposable temporary state.

## Major areas

| Area | Purpose |
|---|---|
| [[Indexing and CDX]] | Discover Wayback captures and persist resumable indexing state. |
| [[Downloading and Retention]] | Acquire archived text safely and decide whether bodies are retained or discarded after scanning. |
| [[Keyword Sets and Scanning]] | Deterministic scoring, required/excluded rules, regex, weights, and rescans. |
| [[Search with Hitlist]] | Fast literal search across the complete indexed/local corpus without creating a scored scan. |
| [[Media]] | Index/download archived images and videos, including embedded/external assets. |
| [[Reports]] | Control standard text, media, error, and analysis outputs. |
| [[Archive Analysis]] | Reconstruct threads, extract identifiers, cluster duplicates, compare snapshots, and build provenance. |
| [[Research Intelligence]] | Search the project as one local evidence corpus. |
| [[AI Relevance]] | Optional second-stage ranking/synthesis over bounded existing evidence. |
| [[Recovery and Project Safety]] | Resume, backup, integrity checking, repair, diagnostics, migration, and compaction. |

## Repository

- [Archive Scout repository](https://github.com/DearStrike4940/archive-scout)
- [Releases](https://github.com/DearStrike4940/archive-scout/releases)
- [Issue tracker](https://github.com/DearStrike4940/archive-scout/issues)

> Archive Scout is intended for research involving publicly archived material. Respect applicable law, archive restrictions, site policies, privacy, and the context of sensitive historical material.