# Quick Start

This is the shortest path from a fresh install to a useful Archive Scout project.

## 1. Create a project

Choose a project/output folder. Archive Scout stores its SQLite database, captures, media, reports, backups, and project configuration under this project root.

Use a dedicated folder for each research project.

## 2. Add the target

Open **Sites and paths** and add the site or URL scope you want to research. Examples of useful scopes include:

- an entire host;
- a host plus path prefix;
- a single exact URL;
- multiple related targets in the same project.

Set the archive date range before starting the run. See [[Sites and Paths]].

## 3. Choose the acquisition strategy

For the standard workflow choose **Index, download, scan, and report**.

If you want to preserve a large text corpus first and decide what to search later, choose **Index and download only (no scanning)**. That mode does not require a keyword set and leaves downloaded captures available for [[Search with Hitlist]] or a later rescan.

See [[Operation Modes]] for every mode.

## 4. Create the keyword set

Open **Keyword sets**, create or import a set, and mark the intended set **Use in next scan**.

Only the currently open checked set is used by the next GUI scan. Older sets remain saved but do not silently create extra scan jobs.

A plain line is an optional keyword:

```text
nothingtoxic
```

Rules can be more specific:

```text
required: jumper
exclude: game
exact: skylight.mov
regex: wtcjumper[0-9]+\.asf
high: ground level | weight=5 | label=Ground-level reference
```

See [[Keyword Sets and Scanning]] for the complete syntax.

## 5. Run

Start the selected operation. Archive Scout will persist indexing/download progress in SQLite as it works.

The **Activity** view reports the current phase. The **Dashboard** summarizes captures, documents, matches, errors, pending work, unscanned downloads, media candidates, and media status.

## 6. Review the results

Use **Results and search** to:

- sort/filter matches;
- inspect matching snippets;
- open the local capture or Wayback replay;
- mark review status;
- add tags and notes;
- export CSV, JSON, Markdown, or a review package.

See [[Results and Review]].

## 7. Regenerate reports whenever needed

Report selection does not delete historical review state. If full scan details were retained, standard reports can be regenerated without rescanning. See [[Reports]].

## Next steps

- Fast literal search over a large saved corpus: [[Search with Hitlist]]
- Images/videos and embedded media: [[Media]]
- Thread reconstruction, duplicates, provenance: [[Archive Analysis]]
- Local semantic/evidence search: [[Research Intelligence]]
- Recovery after an interrupted run: [[Recovery and Project Safety]]