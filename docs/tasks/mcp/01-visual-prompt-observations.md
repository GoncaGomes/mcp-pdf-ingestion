# Visual answers: tagged observations, no assigned dimension meanings

**Side:** MCP (`C:\dev\reviewer-mcp\src\mcp_pdf_ingestion\visual_inspection.py`)
**Priority:** P1
**Blocked by:** —
**Related:** [agent 01](../agent/01-dimension-meaning-rules.md) (the agent
prompt relies on the tags), [MCP 02](02-image-resolution.md)
**Status:** Implemented, not committed. One live CPW run
(`run_20261202T143822+0000_23e44822`). The server repository's TODO and
HISTORY are not updated.

## Implementation

Prompt-only changes to `SYSTEM_PROMPT`. No code, interface or test changed.

- Do not assign a meaning to a dimension (full or partial extent, radius,
  diameter, angle, gap, offset) from its symbol, glyph, name or units. State a
  meaning only when the drawn endpoints show it. Otherwise describe the
  endpoints and say the meaning is not established. Say whether a dimension
  spans a whole feature or part of it.
- For a small or ambiguous label, give the plausible readings and say which
  symbols in the supplied source context match. Say "not legible" when a label
  cannot be read.
- For openings, notches, slots, cut-outs and stubs, state which edge, boundary
  or component they open onto or join, or that they are enclosed, and their
  position relative to any visible feed.
- Answer format: visible observations marked `[seen]`, statements from the
  supplied context marked `[source]`, interpretations marked `[inferred]` with
  their basis. Any hedged reading is `[inferred]`.

Checks: `reviewer-mcp` unit tests 156 OK (5 skipped); `ruff check`,
`ruff format --check` and `git diff --check` pass. No test references
`SYSTEM_PROMPT`.

## Live result

CPW, `qwen3.8-27b`, `max_side` 1280, three visual answers:

- The tags were used consistently in every answer.
- The cut-out was described as opening through the patch's top edge (correct;
  the baseline said bottom).
- No symbol was given a meaning from its glyph. `Wp`'s meaning was stated as
  "not established by the drawing or the provided source".
- Still wrong, on a full-page render: the `Wp` arrowheads were placed on the gap
  to the right ground rectangle (they run from the feed's edge to the end of the
  patch bar), and the `Lpg` arrow was called horizontal (it is vertical). See
  [MCP 02](02-image-resolution.md) and [MCP 03](03-figure-crop-hairlines.md).

The original description follows.

## Problem

The visual model offered unrequested interpretations that the agent then
adopted as facts, and misread small symbols and orientations. The answer format
("Supported physical interpretation and remaining uncertainty") did not
separate what was seen from what was guessed.

## Evidence

From the baseline inspections (`mcp/inspections/*.json` in each run):

- CPW (`run_20261202T104810+0000_1bc7bb3a`), first answer on the `page:3`
  render: "semicircular notch at its bottom centre". The notch opens through
  the top edge.
- Vivaldi (`run_20261202T113507+0000_e0fe38bf`): the figure glyph read as θ;
  in the table transcription, "The Ø in Ø-stub is the diameter symbol"; for
  `d`, "presumably its diameter".

## Proposed change

As implemented above. Keep it within the server's scope: the helper describes
evidence and does not select a design or make reconstruction assumptions
(`reviewer-mcp` `AGENTS.md`).

## Acceptance criteria

- Every statement in a visual answer carries `[seen]`, `[source]` or
  `[inferred]`.
- No `[seen]` statement assigns a meaning to a dimension unless it names the
  endpoints that show it.
- Ambiguous glyphs are reported with alternatives, not normalised to one
  reading.

## Verification

- Unit tests: none (prompt text only; no test references it).
- Live: read the inspection records of the five-paper rerun
  ([agent 05](../agent/05-stress-test-regression-set.md)) and check the three
  criteria above.
