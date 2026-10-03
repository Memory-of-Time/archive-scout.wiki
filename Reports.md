# Reports

The **Reports** page controls which standard outputs Archive Scout generates and which fields appear in them.

## Report groups

### Text and index

- `matches_ranked.txt`
- `matched_urls.txt`
- `wayback_urls.txt`
- `interesting_links.txt`
- `keyword_counts.txt`
- `all_indexed_urls.txt`
- `summary.txt`

### Errors

- `errors.txt`
- `site_issues.txt`

### Media

- `media_indexed.txt`
- `media_downloaded.txt`
- `media_wayback_urls.txt`
- `media_errors.txt`
- `media_summary.txt`

### Archive analysis

- `analysis_summary.txt`
- `forum_threads.tsv`
- `extractions.tsv`
- `legacy_assets.tsv`
- `duplicate_groups.tsv`
- `provenance.tsv`
- `snapshot_diffs.tsv`
- `first_appearances.tsv`

## Presets

The GUI includes presets for:

- **All files and fields**
- **Matched URLs only**
- **No generated reports**

You can still customize outputs/fields individually.

## Match controls

Report settings can control minimum score, ordering/limits, snippet count/length, and links per match. A limit of `0` means all available where indicated by the UI.

## Retain full scan details

**Retain full scan details for later reports, review and AI (recommended)** preserves enrichment needed to regenerate rich reports without rescanning.

If disabled, future scans can omit unused enrichment for leaner storage. Enabling rich fields later may require a local rescan. Download-only runs are lean regardless because they do not create scan enrichment.

## Regenerating reports

Use **Regenerate reports only** when the scan data already exists and you only changed report selections/formatting. This makes no Wayback requests and does not rescan captures.

Hitlist, AI, and manual review exports are separate operation outputs and are not controlled as ordinary report files.