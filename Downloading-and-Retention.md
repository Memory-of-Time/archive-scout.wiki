# Downloading and Retention

After indexing, Archive Scout can replay selected archived captures and save textual content locally.

## What counts as text

The text pipeline supports HTML and common textual web formats including plain text, JSON, XML, JavaScript, CSS, CGI/PHP/ASP-style pages, and related legacy extensions.

The shared resource classifier combines CDX metadata, URL hints, response headers, and bounded payload-prefix evidence. Confident image/video/audio/other-binary content is kept out of the ordinary text corpus.

A stale `text/html` header does not force a known binary payload into `.txt` storage.

## Capture storage

New retained captures are stored under a structure similar to:

```text
captures/YYYY/MM/
```

Filenames are portable, recognizable, URL-derived names with deterministic fallbacks when necessary. The saved `.txt` file retains the response bytes; `.txt` does **not** imply that HTML was stripped or transcoded into a lossy representation.

## Keep versus scan-and-discard

Archive Scout supports durable retention and an opt-in scan-and-discard workflow.

**Keep** is appropriate when you want:

- later rescans;
- exhaustive Hitlist searches over local content;
- manual inspection of raw captures;
- Research Intelligence rebuilds from retained evidence.

**Scan-and-discard** can reduce disk usage, but deliberately discarded bodies remain visible as coverage gaps. Archive Scout does not pretend discarded content is still locally searchable.

## Download-only mode

**Index and download only (no scanning)** saves the text corpus without creating keyword matches or scan enrichment. Captures remain marked as downloaded/unscanned and can later be searched with [[Search with Hitlist]] or scanned locally.

## Partial files and recovery

Downloads are streamed/persisted with recovery state. Invalid range resumes restart the affected file safely rather than appending corrupt bytes. Interrupted work remains resumable.

See [[Recovery and Project Safety]].