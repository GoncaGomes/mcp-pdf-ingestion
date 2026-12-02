# Figure crop missing when parts of the drawing are hairlines

**Side:** MCP (`C:\dev\reviewer-mcp\src\mcp_pdf_ingestion\assets.py`,
`config.json`)
**Priority:** P1
**Blocked by:** —
**Related:** [MCP 02](02-image-resolution.md) (page resolution, the fallback
this avoids), [agent 01](../agent/01-dimension-meaning-rules.md) (the agent
prefers crops for small labels)
**Status:** Open, decision pending (option a or b)

## Problem

`list_assets` reports `region_available: false` for some vector figures, so
the agent can only inspect the whole page. A crop of the figure alone is much
sharper than a page render: at 2048 px, about four times the detail for a
figure a quarter of the page high.

The cause is in figure detection. Drawing primitives thinner than the rule
threshold are classified as table rules, not as figure parts, so they never
join the figure's cluster. When the lower part of a figure is drawn only with
hairlines, as a side view, a layer stack or dimension lines usually are, the
detected cluster stops above them. The caption is then further from the cluster
than `caption_region` allows, and the figure gets no region.

Side views and layer stacks drawn this way are common in antenna papers, so
this affects many architectures, not one.

## Evidence

CPW paper, page 3, reproduced with the server's own `build_assets`:

- One drawing cluster found: y = 318–548 pt. Caption "Fig. 1." at y = 596 pt.
- Gap 48 pt; the limit is `caption_region` 3 line heights × 12.22 pt =
  36.7 pt. `_figure_region` returns `None`.
- The side view marked `h` (y = 574–585 pt) is drawn only with hairlines
  (heights 0.3 pt, or zero width), so it is not part of the cluster.
- In `run_20261202T143822+0000_23e44822`, Figs. 2–10 of the same paper all
  have `region_available: true`.

## Proposed change

Options:

- **(a) Config only.** Raise `caption_region` from 3 to about 4.5 line
  heights. One line, but it applies to every figure and table in every paper,
  and it can attach a caption to the wrong drawing.
- **(b) Detection.** Let thin primitives and short dimension labels that lie
  within the figure's horizontal extent and close below or above an existing
  drawing cluster join that cluster, before the caption is matched. Thin
  primitives that form a table (aligned rules bounding text) keep their current
  role.

Recommendation: **(b)**. It fixes the cause and leaves the caption distance
unchanged. It is a detection change in the server, so it follows that
repository's process: a block in its PLAN/TODO, its tests, and owner review.

## Acceptance criteria

- CPW Fig. 1 gets a region that includes the side view and the `Wg`, `Wf` and
  `h` labels, without the caption.
- No existing figure or table region in the server's test fixtures changes,
  except where a hairline part now joins its own figure.
- A table with hairline rules directly below a figure keeps its own region and
  does not merge into the figure.

## Verification

- Unit tests: a synthetic PDF (`tests/pdf_fixtures.py`) with a vector figure
  whose lowest part is hairlines, a caption below it, and a hairline-ruled
  table near another figure.
- Corpus: run `list_assets` on the five stress-test papers before and after and
  compare `region_available` and regions per figure.
- Live: the next five-paper rerun inspects CPW Fig. 1 as a crop.
