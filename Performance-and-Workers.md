# Performance and Workers

Worker settings control concurrency, but the highest value is not automatically the fastest value. Archive Scout also enforces request pacing and host-level recovery independently of thread count.

## Current worker ceilings

| Setting / path | Current behavior |
|---|---|
| **Download workers** | Configured range is **1–32**; default is 10. |
| **Scanner workers** | `0` = automatic; explicit normal rescans accept **1–32**. |
| **CDX workers** | Normalized to **1–12**; default is 10. Effective concurrency may be lower for a particular page batch. |
| **Scan-and-discard scanner workers** | Separately bounded to **1–8** while acquisition workers are active. |
| **Local rescan automatic mode** | Chooses a bounded CPU-aware value, with an automatic ceiling of 8. |
| **Local embedded-media discovery** | Uses bounded worker counts; some discovery paths cap at 8. |

## Scanner in v1.0.2

The v1.0.2 release retains the optimized scanner CPU path. Current scanner improvements include:

- proximity scoring;
- normalization/count reuse;
- bounded sentence/paragraph segment work;
- lower-allocation literal counting;
- one-read local rescans;
- malformed-markup tail handling.

This means a faster CPU and SSD can improve local rescans substantially, but adding 32 threads to a CPU-bound scan will not produce a 32× improvement.

## Tuning approach

For pure local rescans, benchmark several worker counts rather than assuming maximum is best. A practical sequence on a modern 12th-generation Intel or similar workstation is:

```text
8 → 12 → 16 → 24 → 32
```

Keep the fastest stable result for your project type.

For older dual-core hardware, 32 scanner workers is usually excessive. For modern many-core systems, 12–24 may often be more efficient than 32 depending on page size, keyword complexity, Python overhead, and storage latency.

## Network-bound operations

Increasing workers does not bypass:

- CDX start pacing;
- replay start pacing;
- shared Wayback 429/503 recovery gates;
- network latency;
- server-side availability.

Use concurrency to overlap permitted work, not to increase request frequency beyond Archive Scout's pacing policy.

Per-target **Download workers** and **Replay delay** overrides are now honored by the text acquisition pipeline. When those runtime overrides differ between targets, Archive Scout runs bounded target phases so the selected worker count/delay actually applies while the process-wide Wayback pacing floor and cooldown gate remain shared.

## Storage

Large projects benefit from fast NVMe storage and ample free disk space. Retained captures, media, reports, SQLite state, backups, and temporary partial downloads can all contribute to project size.