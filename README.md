# Comparator Freeze Pack

This pack freezes the comparator state after the full regression suite passed.

## Included files

- `COMPARATOR_HARDENING_SPEC_V1.md` — frozen comparator contract
- `REGRESSION_STATUS.md` — what was tested and what passed
- `PAPER_EXAMPLES_BY_HAND.md` — hand-checkable examples for paper review
- `FRAMEWORK_NEXT_ROADMAP.md` — practical roadmap for the next stage

## Frozen status

The comparator is treated as **fully frozen for the tested scope**:

- baseline regression: pass
- full hostile regression: pass
- fuzz regression: pass
- false mismatches: none observed
- false matches: none observed
- raw exceptions: none observed
- hangs/cycles: none observed

## Intended repo use

Suggested placement:

- docs/specs/
- docs/tests/
- docs/examples/
- docs/roadmap/

Or keep as-is as an initial drop.
