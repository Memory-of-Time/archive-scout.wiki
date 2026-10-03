# Research Intelligence

Research Intelligence treats a completed Archive Scout project as one searchable evidence corpus rather than a collection of isolated scan runs.

## What it combines

The local research index can combine:

- full-text evidence;
- compact vector representations;
- extracted entities/identifiers;
- duplicate clusters;
- deterministic Archive Scout scores;
- hyperlinks and provenance relationships;
- reconstructed forum relationships;
- capture timestamps.

## Build or refresh

Run **Build or refresh Research Intelligence** after enough relevant material has been downloaded/scanned. This is local project work and does not itself make Wayback requests.

## Local search

The built-in `local-hash` backend is dependency-free and private. Source installations can optionally use the `research` extra and a FastEmbed backend for local neural embeddings.

AI is **not required** for ordinary Research Intelligence search.

## Evidence graph and chronology

Research results can expose relationships between documents and show chronological context, helping distinguish an early source from later copies/reposts.

## Deep AI research

Optional deep review sends only a bounded evidence set to the selected provider. Archive text is treated as untrusted source material, and model claims are expected to cite supplied document IDs.

For provider setup and the separate scan-ranking workflow, see [[AI Relevance]].