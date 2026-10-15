# MCP PDF ingestion task status

Updated: 2026-10-15. Scope: this repository only.
Read `AGENTS.md` and the selected task in `PLAN.md` before editing.

## Current work

- MCP-01: `done`, consistent with the existing owner-maintained task table.
- MCP-02: `done`.
- Assigned block: MCP-11B CI portability review fix (authorized 2026-10-15); no live requests.
- MCP-11B CI portability review fix: `review_pending`; implemented, local checks passed; owner acceptance pending.
- Visual evidence review: `review_pending`; steps 1 and 2 `implemented`; owner acceptance pending.
- MCP-03, MCP-04 and MCP-05: `done`; implementation and batch validation complete.
- MCP-06 and MCP-07: `done`; implementation and batch validation complete.
- MCP-08A and MCP-08B: `done`; implementation and batch validation complete.
- MCP-09A and MCP-09B: `done`; implementation and batch validation complete.
- MCP-10 and MCP-11A: `done`; prior HISTORY/resume recorded no owner acceptance.
- MCP-11B: `done`; implementation checks passed, real execution/manual review pending.

Statuses: `pending`, `in_progress`, `review_pending`, `done`, `blocked`.
Only explicit owner acceptance permits `done`. The current CI portability review fix
runs focused probe/Windows portability checks and the repository checks at its final boundary.

## Thread and commit tracking

One task row is a deliverable, usually one owner-made commit. A task can span
several assigned blocks/threads. Intermediate blocks leave the parent `in_progress`;
only the final block can mark it `review_pending`. Owner acceptance permits `done`.
Do not automatically start an unassigned block; targeted review fixes are authorized, not live requests.
Use PLAN for scope and commit messages.

Observed 2026-09-29: branch `feat/pdf-evidence-tool`; initial local change only
added `.env` to `.gitignore` and is preserved. No Git mutations. MCP-10/MCP-11A
table statuses reconciled with their prior review_pending HISTORY/resume; no new
owner acceptance inferred. Earlier owner-maintained statuses are unchanged.

## Tasks

| ID | Deliverable | Status |
| --- | --- | --- |
| MCP-01 | Six neutral tools, no reviewer policy | done |
| MCP-02 | One configured PDF and isolated run directory | done |
| MCP-03 | Repeatable, complete page reads | done |
| MCP-04 | Complete section reads by ID | done |
| MCP-05 | Paginated textual search | done |
| MCP-06 | Unambiguous assets without consumption quotas | done |
| MCP-07 | Paginated, filtered asset catalog | done |
| MCP-08A | Exact crops and full-page images | done |
| MCP-08B | Reuse of materialized images | done |
| MCP-09A | One-call visual helper and diagnostics | done |
| MCP-09B | Visual questions through get_asset | done |
| MCP-10 | Package identity and setup alignment | done |
| MCP-11A | Complete local stdio contract verification | done |
| MCP-11B | Standalone probes and handoff evidence | done |

Dependencies follow table order. Real endpoint and consumer integration are deferred;
the coding agent does not inspect or modify the consumer repository.


Block progress: `pending`, `in_progress`, `implemented`, `blocked`. `implemented`
means its specified checks passed; it does not mean owner acceptance of the task.

## Blockers and external evidence

- Exact input located: `papers/004_microstrip_patch.pdf`; catalog ran without a model.
- Models/endpoint credentials remain owner-selected; never put their values here.
- Earlier Windows chmod test failure is addressed with a POSIX-only mode assertion;
  location/cache/persistence assertions remain on Windows. Full results below.
- Five corpus tests require `REVIEWER_WORKSPACE`; no corpus/remote checks enabled.
- Owner reviews scientific accuracy; later consumer integration remains separate.

## Deferred limitations

- Inherited heading, table and equation extraction errors need reproduced cases
  before changes. They are not an instruction to retune the parser now.
- Multipage asset images cover only the stored first-page region and explicitly report partial coverage.
- Full-page images are available through page:N; no stitching or missing-region inference.
- Full-document OCR, new detection families, semantic retrieval, automatic fallback
  and global optimization budgets are outside this plan.

## Resume note

- MCP-11B CI portability review fix: `review_pending` (2026-10-15); authorized block implemented, owner acceptance pending.
- Started from clean main at 145808d; no Git mutations; prior visual review remains `review_pending`.
- CI log: three test failures from Windows 8.3 path spelling and non-venv console location assumptions.
- tests/test_probe_mcp.py: setUp resolves the temporary root; executable test uses sysconfig's scripts directory.
- PLAN/HISTORY/TODO record scope/results; executable existence, paths with spaces and diagnostic checks retained.
- Focused .venv/Scripts/python.exe -m unittest discover -s tests -p "test_probe_mcp.py" -q: exit 0, 21 passed.
- Windows portability: .venv/Scripts/python.exe tmp/ci-portability/verify_windows_portability.py: exit 0, 21 real-8.3-alias tests + 1 simulated install-layout test passed.
- Full .venv/Scripts/python.exe -m unittest discover -s tests -p "test_*.py" -q: exit 0, 156 run, 151 passed, 5 corpus skips.
- uv run ruff format: exit 0 (one visual_inspection.py blank line); uv run ruff format --check: exit 0, 41 files; uv run ruff check: exit 0.
- .venv/Scripts/basedpyright.exe: exit 0, 0/0/0; .venv/Scripts/vulture.exe and git diff --check: exit 0.
- Existing Windows .venv CPython 3.14.3 reused; UV_NO_SYNC=1, no dependencies/Git/consumer changes or live calls; logs in tmp/ci-portability/.
- Stop for owner review and CI rerun; Windows CI Python 3.12/Linux remain unverified; prior visual review limitations remain in HISTORY.
