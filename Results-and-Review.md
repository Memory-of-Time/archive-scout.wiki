# Results and Review

**Results and search** is the human review surface for scored scan matches.

## Review actions

For a selected result you can:

- inspect matching snippets;
- open the local capture;
- open the archived Wayback replay;
- copy the original URL;
- add notes;
- add tags;
- assign a review status;
- jump to the next unreviewed match.

## Review statuses

Archive Scout currently supports:

- Unreviewed
- Relevant
- Possibly relevant
- False positive
- Duplicate
- Dead end
- Needs follow-up

Review state is separate from deterministic Archive Scout scoring. Changing a human review does not rewrite the scanner score.

## Exports

The Results page supports manual exports including:

- CSV
- JSON
- Markdown
- Review package

These exports are separate from the automatic files controlled by [[Reports]].

## Search and sorting

Use the result filters/search controls to narrow a large match set rather than regenerating the entire acquisition. If you need to search all retained captures for a new literal that was not in the original scan, use [[Search with Hitlist]] or create a new local rescan.