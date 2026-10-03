# Media

Archive Scout has a separate image/video pipeline so binary media does not contaminate the text corpus.

## Media storage

Downloaded media is organized into two flat directories:

```text
media/images/
media/videos/
```

Supported image/video extensions include both modern and legacy web formats. Media files retain their actual/native format when validation identifies it.

## Main media controls

The Media page controls whether to include images/videos, include or exclude extensions, snapshot strategy, date scope, maximum size, and whether external embedded hosts are allowed.

In v1.0.2 the multiline input areas are explicitly outlined across Windows, macOS, and Linux. **Media sites/paths**, **Include extensions**, and **Exclude extensions** are also placed in labeled groups so it is clear where each one-per-line list is entered.

When **Also download media during text and download-only runs** is enabled, these media controls apply to those workflows as well.

## Snapshot strategy

Media selection is resolved independently from the main text query. `earliest`, `latest`, or `all` is applied locally to eligible captures, using archive `urlkey` where available.

This means an `earliest` media choice does not silently force the text query to use `collapse=urlkey`.

## Deferred media from text replay

If a capture looked textual from metadata but bounded payload inspection proves it is media, Archive Scout records a durable deferred media candidate. Text processing finishes first; the standard media pipeline later resolves/downloads it according to the Media-page policy.

It is not completed as a fake `.txt` page.

## Embedded/external media

External embedded-media mode follows this sequence:

1. index/download text;
2. parse saved pages;
3. discover media references;
4. persist candidate URLs;
5. resolve exact archived captures;
6. download through the normal media downloader.

Recognized patterns include standard `img`/`video`/`source` references, lazy-load attributes, `srcset`, posters, `object`/`embed`, FlashVars, legacy player configuration, CSS URLs, Open Graph/Twitter metadata, preload hints, direct media links, embedded Wayback URLs, and extensionless URLs with media context.

## Unavailable hosts

When Wayback reports an external host as excluded/blocked, Archive Scout records the site-specific condition and avoids repeatedly hammering the same unavailable host. See [[Troubleshooting and Site Issues]].