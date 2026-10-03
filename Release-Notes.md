# Release Notes

## 1.0.2

v1.0.2 is a focused **interface and per-target correctness release**. Project schema remains **11**.

Main changes:

- explicit theme-aware outlines for multiline text-entry areas across Windows, macOS, and Linux;
- labeled Media editor groups for Media sites/paths, Include extensions, and Exclude extensions;
- normalized **Configure current target…** identities with a visible active-override summary;
- target-specific CDX signatures/date scopes remain attached to their captures through text replay and local scanning instead of being filtered by the global project signature;
- per-target Download workers and Replay delay settings are honored through bounded target acquisition phases;
- existing v1.0.1 rate-limit, scrolling, recovery, scanner, media, report, and project-safety behavior is retained.

## 1.0.1

v1.0.1 was the first corrective release after the initial public release. It strengthened operation-wide 429/503 deferral handling, shared recovery deadlines, restart-safe Retry-After state, focus/scroll behavior, interpreter-wide wheel routing, and cross-platform CI portability while keeping schema 11.

## 1.0.0

The initial public release established the cross-platform GUI/CLI workspace, resumable CDX/Timemap indexing, text/media acquisition, deterministic scanning, reports, review state, Research Intelligence, optional AI relevance, archive analysis, project recovery, and schema 11.

For the complete repository history, see the project's `CHANGELOG.md`.