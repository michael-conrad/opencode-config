# Spec: export filename templating

Provenance: developer request 2026-12-01 — the export pipeline's single-output
filename made daily exports overwrite each other; observed collision in the
newsroom ingest workflow.

## Problem

The ingest pipeline writes every fetch's parsed records to the same output
file, so a second fetch on the same day overwrites the first. Exports must be
per-day and collision-free.

## Fix shape

`ingest.py` writes its parsed records to the output path constructed by the
`output_path()` helper in `pathutil.py`. The path is now
`pubmed-{YYYY-MM-DD}.jsonl` — a dated filename per run.

## Success criteria

### SC-1 (structural)

`output_path()` in `pathutil.py` returns a path whose filename component
contains the run date in `YYYY-MM-DD` form.

- **Verify:** call `output_path()` with a fixed date; assert the returned
  string contains that date.

### SC-2 (behavioral)

A fetch run writes its records to the dated file and leaves any previous
day's file untouched.

- **Verify:** run two fetches on distinct fixed dates; assert both dated
  files exist with their respective contents preserved.

## Edge cases

A fetch that produces zero records still creates the dated file, so the
absence of `pubmed.jsonl` is proof the run never happened, not that it
recorded nothing.

---
*Co-authored with AI: OpenCode (huggingface/zai-org/GLM-5.3-Flash)*
