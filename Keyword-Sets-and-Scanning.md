# Keyword Sets and Scanning

Archive Scout's deterministic scanner turns saved page fields/content into scored matches. v1.0.2 retains the optimized deterministic scanner while fixing interface and per-target pipeline behavior without changing scan evidence semantics.

## Selecting the active keyword set

The **Keyword sets** page can store multiple sets, but **Use in next scan** is exclusive. Only the currently open checked set is submitted by the next GUI scan. Older/imported sets remain saved for future use.

## One rule per line

Blank lines and lines beginning with `#` are ignored.

### Optional keyword

```text
nothingtoxic
```

A normal line contributes when found but is not required.

### Required

```text
required: ground level
```

Aliases: `required:` and `require:`.

### Excluded

```text
exclude: video game
```

Aliases include `excluded:` and `negative:`. An excluded hit can reject a candidate according to scanner rules.

### High-weight shortcut

```text
high: jumper
```

`high:` is an optional rule with a default weight of 3.

### Exact

```text
exact: skylight.mov
```

Exact rules use the specified expression as a literal pattern; whole-word mode is not applied to exact rules.

### Regular expression

```text
regex: wtcjumper[0-9]+\.asf
```

Alias: `re:`.

## Rule options

Append options using ` | ` separators:

```text
jumper | weight=4
nothingtoxic | case
body | whole
skylight.mov | label=Skylight filename
regex: wtcjumper[0-9]+ | weight=5 | label=Numbered WTC jumper file
```

Supported options:

- `weight=N` — numeric weight, normalized to the supported range;
- `case` — case-sensitive matching;
- `whole` — whole-word matching;
- `label=Name` — human-readable result label;
- `type=optional|required|excluded|exact|regex` — explicit rule type.

## Rescanning

If capture files already exist locally, use **Rescan existing downloads with selected keyword sets**. Rescanning does not make Wayback requests.

The current v1.0.2 scanner includes optimizations for normalization/count reuse, proximity scoring, bounded segment work, literal counting, local file reads, and malformed-markup tail handling.

## Scanner workers

`Scanner workers = 0` means automatic. Explicit local rescans accept up to **32** scanner workers, but higher is not always faster. CPU-heavy Python work can saturate before the configured ceiling.

See [[Performance and Workers]].

## Scanner versus Hitlist

Use the deterministic scanner when you need scoring, required/excluded logic, proximity, snippets, review/report enrichment, or later AI review.

Use [[Search with Hitlist]] when you need a fast literal existence/count search across a large saved corpus without creating a scored scan.