# Archive Analysis

Archive analysis operates on saved project evidence to reconstruct relationships and produce higher-level reports.

## Main analysis outputs

Archive Scout can:

- reconstruct forum threads/posts from supported saved pages;
- extract identifiers and useful artifacts;
- identify legacy embedded assets;
- cluster exact/near duplicate material;
- compare snapshots;
- calculate first appearances;
- build provenance relationships.

Typical output files include:

```text
analysis_summary.txt
forum_threads.tsv
extractions.tsv
legacy_assets.tsv
duplicate_groups.tsv
provenance.tsv
snapshot_diffs.tsv
first_appearances.tsv
```

## Run archive recovery and analysis

Use this operation when you want the full analysis workflow over the current saved project.

## Rebuild forum threads only

Use **Rebuild forum threads only** when you only need to regenerate thread/post relationships without rerunning every analysis component.

## Merge another project

Archive Scout can merge another Archive Scout project, including captures, downloads, scans, review state, notes/tags, media, and extraction results. Use normal backups before major merges.

## Relationship to Research Intelligence

Archive analysis produces deterministic structures and evidence relationships. [[Research Intelligence]] can then use full text, vectors, entities, duplicate clusters, timestamps, scores, and these relationships as one local evidence corpus.