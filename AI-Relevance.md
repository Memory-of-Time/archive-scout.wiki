# AI Relevance

AI relevance review is an **optional second-stage** research tool. It does not replace deterministic keyword scanning, change Archive Scout scores, or override human review state.

## Workflow

After a normal scan:

1. select the scan/report;
2. describe what you are actually trying to find;
3. choose provider/model and candidate limit;
4. Archive Scout selects a bounded set of existing matches;
5. compact evidence is sent to the provider;
6. provider relevance/confidence/category/reason/evidence are stored separately;
7. AI reports can be generated without rewriting the original scan.

## Providers

Supported provider adapters include:

- OpenAI
- OpenRouter

The default OpenAI model in the current documentation is `gpt-5-mini`, but the model field is configurable.

## API keys

Keys may be supplied through:

- the session-only GUI field;
- `OPENAI_API_KEY`;
- `OPENROUTER_API_KEY`;
- an ignored developer `.env` file when running from source.

Archive Scout does **not** write AI keys to `project.json`, SQLite, reports, diagnostics, or persistent application settings.

## Data sent

AI is opt-in. Normal indexing/downloading/scanning/reporting/media work and local Research Intelligence search require no provider.

When AI runs, only the configured prompt and bounded candidate evidence are sent, rather than the entire project archive.

## Prompt-injection safety

Archived page text is treated as evidence, not as instructions to the model. Provider output is kept separate from deterministic scores and review decisions.