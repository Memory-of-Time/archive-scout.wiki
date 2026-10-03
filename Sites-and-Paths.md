# Sites and Paths

The target definition controls which Wayback captures Archive Scout indexes. Treat it as the boundary of the project rather than as a keyword search.

## Target types

Archive Scout can work with:

- a host/domain;
- a host with a path prefix;
- exact URLs;
- multiple related targets in one project.

Use the narrowest scope that still contains the material you need. This reduces CDX traffic, database size, and downstream download work.

## Date range

Set the archive start/end dates before indexing. Range membership matters to indexing coverage and to local earliest/latest media selection.

Changing a date range can legitimately produce new work even when the host/path is unchanged.

## Configure current target

Place the cursor on a target line and choose **Configure current target…** to give that target its own date range, match type, CDX result limit, download-worker count, CDX delay, or replay delay.

In v1.0.2 these overrides are honored in **both Simple and Advanced mode**. Archive Scout stores them under the target's normalized identity, carries target-specific CDX signatures/date scope into replay and scanning, and shows an active-override summary beneath the button. Target-specific replay worker/delay settings run as bounded target phases and still cannot weaken the shared Wayback pacing floor.

## CDX parameters

Advanced users can add supported CDX filters/parameters. Archive Scout maintains its own strategy, resume, coverage, and classification state; avoid changing advanced parameters casually in the middle of a project.

The request preview shows the first request produced by the current strategy and provides **Copy request URL** for inspection/debugging.

## URL input notes

Archive Scout normalizes copied CDX URLs and wholly encoded targets at input. Ordinary escaped paths are preserved. Query values are quoted at the request boundary; if a target URL contains nested query characters such as `&`, `+`, `%`, or `#`, preserve their encoded meaning.

## Broad versus exact targets

Broad ranges are usually handled with coverage-aware resumable indexing. Exact/narrow targets may follow different query strategies because they have different server-side costs.

For details, see [[Indexing and CDX]].