# Automation CLI

Archive Scout ships a separate console interface over the same project/database/operations engine as the GUI.

Packaged releases include `ArchiveScoutCLI`. Source installations expose the equivalent `archive-scout` command.

## Common commands

```text
archive-scout init project.json --output-dir ./research --target "example.com/*" --keyword video --format json
archive-scout run project.json --mode all --format jsonl
archive-scout status project.json --format json
archive-scout search project.json --query "google video" --format json
archive-scout results project.json --limit 500 --format jsonl
archive-scout errors project.json --format json
archive-scout ai-review project.json --query "find likely eyewitness references" --limit 50 --format json
archive-scout research project.json --query "where did this filename spread?" --format json
archive-scout research project.json --query "where did this filename spread?" --ai --format json
archive-scout research-index project.json --format jsonl
```

The legacy form `archive-scout project.json --mode all` remains accepted.

## Output formats

- `text` — human-readable console output;
- `json` — one final JSON object on stdout, progress suppressed;
- `jsonl` — streaming machine-readable records including progress.

Diagnostics/unexpected failures go to **stderr**. Automation should parse JSON/JSONL, not human text.

## Exit codes

| Code | Meaning |
|---:|---|
| 0 | Completed successfully |
| 1 | Unexpected application failure |
| 2 | Invalid arguments/project/configuration |
| 3 | Safely deferred by network/rate-limit conditions; queues remain resumable |
| 130 | Interrupted by user; shared stop handling saves resumable state |

## Read-only commands

`status`, `search`, `results`, and `errors` are read-only and open SQLite in query-only mode.

`search` uses the already-built Research Intelligence index and does not contact an AI provider. `research --ai` and `ai-review` are the CLI research operations that require external AI credentials.

## Bot compatibility

Machine-readable stdout is part of the automation contract. Do not mix diagnostic prose into stdout when integrating a bot or orchestration service.