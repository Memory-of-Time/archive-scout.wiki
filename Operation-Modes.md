# Operation Modes

Archive Scout exposes multiple operations over the same persistent project. Choosing the right mode prevents unnecessary network work.

| GUI operation | What it does |
|---|---|
| **Index, download, scan, and report** | Queries CDX, downloads pending text captures, scans only the keyword set marked **Use in next scan**, and writes reports. |
| **Index and download only (no scanning)** | Indexes and downloads text without creating scan jobs/matches. Ideal for acquisition-first projects. Optional media can run afterward if enabled. |
| **Index, download, scan, then download external embedded media** | Completes text work first, discovers external media references from saved pages, resolves archived copies, then downloads them. |
| **Index URLs only** | Queries CDX and stores capture metadata without downloading pages. |
| **Download and scan pending URLs** | Acquires pending text captures and scans them with the currently selected keyword set. |
| **Resume interrupted work** | Continues the saved incomplete operation/queue without automatically retrying unrelated prior errors. |
| **Rescan existing downloads with selected keyword sets** | Reads saved files locally and creates new scan runs without Wayback requests. |
| **Retry only errored URLs** | Retries unresolved text/media errors; valid local text may be rescanned instead of downloaded again. |
| **Regenerate reports only** | Recreates reports from saved scan data without downloading or rescanning. |
| **Check project integrity** | Checks database/file relationships without deleting project data. |
| **Repair project and rebuild indexes** | Creates a safety backup, repairs stuck/missing-file state, and rebuilds full-text indexes. |
| **Create project backup** | Creates a consistent SQLite backup in the project backup folder. |
| **Export diagnostic package** | Produces a sanitized diagnostics ZIP with settings/integrity/error/network information. |
| **Import an existing archive folder** | Imports previously saved HTML/text files into the project. |
| **Index and download selected media** | Indexes and downloads selected image/video formats. |
| **Index media URLs only** | Stores media capture metadata without downloading files. |
| **Download pending media** | Downloads already-indexed pending media records. |
| **Retry only errored media** | Retries unresolved media download errors. |
| **Run archive recovery and analysis** | Reconstructs forum threads, extracts identifiers/legacy embeds, clusters duplicates, compares snapshots, and builds provenance reports. |
| **Build or refresh Research Intelligence** | Builds the local vector/entity/duplicate/evidence index without Wayback requests. |
| **Rebuild forum threads only** | Recreates forum relationships from saved pages without rerunning all analysis. |
| **Merge another Archive Scout project** | Merges captures, scans, reviews, notes, tags, media, and extraction results from another project. |
| **Search with Hitlist** | Literal search across every indexed URL and every available local text capture without scored scanning/research enrichment. |
| **Compact project storage** | Reclaims verified redundant/regenerable storage while preserving unique evidence. |

## Common choices

**I want everything first, then I will decide what to search.**  
Use **Index and download only (no scanning)**, followed later by [[Search with Hitlist]] or a rescan.

**I already downloaded the pages and only changed keywords.**  
Use **Rescan existing downloads**. Do not re-download the site.

**The previous run stopped because Wayback became unavailable/rate-limited.**  
Use **Resume interrupted work**. See [[Recovery and Project Safety]].

**I only want an inventory of archived URLs.**  
Use **Index URLs only**. `reports/all_indexed_urls.txt` can be generated for index-only projects.