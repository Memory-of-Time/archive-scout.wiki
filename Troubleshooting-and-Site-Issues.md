# Troubleshooting and Site Issues

Archive Scout distinguishes local/project failures from Wayback/site-specific availability problems.

## Rate limits and service errors

Wayback responses such as 429/503 can trigger a coordinated host-wide pause. This is intentionally shared across relevant workers in the process so multiple concurrent tasks do not multiply pressure on the archive.

A safely deferred operation should remain resumable rather than being treated as a destroyed project.

## Connection failure

Archive Scout can use available HTTP transports/fallbacks according to the environment/proxy setting. If all supported methods fail repeatedly, the project queue should remain saved for later resume.

## Site-specific archive restrictions

Archive Scout records known site/host problems instead of endlessly retrying every candidate. Examples can include:

- archive exclusions;
- robots restrictions;
- unavailable captures;
- access restrictions;
- invalid replay pages;
- origin/server errors;
- TLS/connection failures;
- repeated rate limits/timeouts.

These conditions appear in Errors/site-issue reporting where applicable.

## Media host blocked/unavailable

External-media discovery can encounter a host that Wayback does not serve. Archive Scout records the host-level condition and avoids repeating thousands of futile lookups in the same project.

## Index appears empty

Check, in order:

1. target host/path spelling;
2. archive date range;
3. advanced CDX filters;
4. whether you requested an exact path versus a wildcard/prefix scope;
5. `errors.txt` and `site_issues.txt`;
6. Activity/network recovery events.

## Captures indexed but not searchable

Indexed metadata is not the same thing as retained text. A capture may be:

- not yet downloaded;
- intentionally discarded after scanning;
- missing/unreadable locally;
- classified as non-text;
- partial/incomplete.

[[Search with Hitlist]] reports these gaps explicitly.

## Project seems stuck after a crash

Use [[Recovery and Project Safety]]: resume first; if state is clearly inconsistent, run integrity checking and only then use repair.