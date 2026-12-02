# Image resolution for visual questions

**Side:** MCP (`C:\dev\reviewer-mcp\src\mcp_pdf_ingestion\config.json`)
**Priority:** P1
**Blocked by:** —
**Related:** [MCP 01](01-visual-prompt-observations.md),
[MCP 03](03-figure-crop-hairlines.md) (crops give more detail than any page
resolution)
**Status:** Implemented, not committed. No live run yet. The server
repository's TODO and HISTORY are not updated.

## Implementation

`images.max_side` changed from 1280 to 2048 pixels. This is the longest side of
the PNG sent with a visual question. Crops and full-page renders both use it
(`crops.crop_png`, zoom = `max_side` / longest side of the clip).

Checks: `reviewer-mcp` unit tests 156 OK (5 skipped); `git diff --check`
passes. The only other mention of 1280 is the archived `docs/legacy/PLAN.md`,
left unchanged.

## Problem

When no figure crop is available, the agent inspects a full-page render. An A4
page at 1280 px is about 110 dpi, and labels, subscripts and arrowheads in a
dimensioned drawing are a few pixels across. Every architecture depends on
reading these.

## Evidence

- CPW baseline (`run_20261202T104810+0000_1bc7bb3a`): the wrong notch
  direction came from the `page:3` render.
- CPW after MCP 01 (`run_20261202T143822+0000_23e44822`): on the same render,
  the `Wp` arrowheads were misplaced and the `Lpg` arrow was called horizontal.
  At 1280 px the `Wp` arrow is about 55 px long.
- Vivaldi baseline (`run_20261202T113507+0000_e0fe38bf`): a small glyph read as
  θ.
- Baseline inspections report about 2.6k–2.9k prompt tokens for image, question
  and context together.

## Proposed change

As implemented. If the endpoint shrinks images above its own limit, the gain is
lost; check the image tokens reported by the next run.

## Acceptance criteria

- Full-page renders are 2048 px on their longest side.
- Visual answers on dimensioned drawings misplace fewer arrowheads and misread
  fewer glyphs than the baseline.
- Visual question time and tokens stay acceptable (80–161 s per
  question with `qwen3.8-27b` at 1280 px in
  `run_20261202T143822+0000_23e44822`).

## Verification

- Unit tests: existing crop tests (`tests/test_crops.py`) pass.
- Live: compare `usage.prompt_tokens` and `duration_seconds` in the inspection
  records of the next five-paper rerun with the baseline, and the CPW `Wp` and
  `Lpg` readings with the figure.
