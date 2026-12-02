# Figure crop missing when parts of the drawing are hairlines

**Side:** MCP (`C:\dev\reviewer-mcp\src\mcp_pdf_ingestion\assets.py`,
`config.json`)
**Priority:** P1
**Blocked by:** —
**Related:** [MCP 02](02-image-resolution.md) (page resolution, the fallback
this avoids), [agent 01](../agent/01-dimension-meaning-rules.md) (the agent
prefers crops for small labels)
**Status:** Implemented (option (b), owner decision 2026-12-02), review
pending. No live run yet.

## Implementation

`assets._geometry` now keeps the thin primitives it used to drop (vertical
hairlines, short strokes) and passes them, with the rules and small
arrow-like clusters (dimension lines with filled arrowheads, no thicker than
half a line), to a new `_with_parts`. It extends each drawing cluster before
the caption is matched:

- A part joins when it lies on the page, within the cluster's width, outside
  any table, and within `figure_part_gap` line heights (new heuristic, 2.0) of
  the cluster, of a joined part or of a smaller-type label within the
  cluster's width. Dimension labels therefore bridge a top view and a side
  view.
- Captions, body-size text and prose lines between the two block the join,
  including captions wider than the drawing.
- A table is a group of aligned rules bounding text (`_ruled_regions` with a
  text line inside). PyMuPDF's `find_tables` is not used here, because it also
  reports figures drawn as grids.
- Smaller-type labels next to a joined part (e.g. `h`) are kept with it.
- A cluster that gains no part, or one that extends beyond the page, is
  unchanged.

Supporting fix: `_with_labels` (via `_figure_region`) no longer grows a figure
into the smaller-type rows of a ruled table directly below it. Without this,
the third acceptance criterion failed, before and after this change.

Checks: 157 unit tests OK (5 skipped); `ruff check`, `ruff format --check`,
`basedpyright`, `vulture` and `git diff --check` pass. New fixture
`pdf_fixtures.build_hairline_figures` and test
`test_hairline_parts_join_their_figure_and_ruled_tables_stay_apart`, which
fails with `figure_part_gap` 0. `test_invalid_candidates_are_excluded_before_association`
now pins `FIGURE_PART_GAP` to 0: its zero-width stroke is a valid hairline
25 pt below the valid shape and would otherwise join it.

Corpus (14 PDFs: the five run papers, `antenna-paper-extraction` fixtures
001–008 and the playground paper; 242 figures and tables). Four regions
changed, each checked on a render. No other region changed.

- CPW Fig. 1 (p. 3): none → `(184.11, 294.4, 434.39, 585.08)`, with the `W`
  dimension, the side view and the `Wg`, `Wf` and `h` labels, without the
  caption.
- `005_cp_patch` Fig. 3 (p. 4): none → the full plot with axes and labels.
- `005_cp_patch` Fig. 6 (p. 6): now includes the y-axis tick labels and title,
  which were cut before.
- `006_deployable_helix_cubesat` Fig. 5 (p. 7): none → all three panels with
  their ground planes, dimensions and `(a)`–`(c)`.

Remaining: `006` Fig. 2 (p. 4) keeps its earlier partial, low-confidence
region. Its lobes are small compact drawings, not hairlines; joining them
puts the panels nearer Figure 1's caption than their own. `005` p. 5 has a
pre-existing off-page drawing cluster that is left as is.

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
repository's process: this task note, its tests, and owner review.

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
