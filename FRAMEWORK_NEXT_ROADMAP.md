# Framework Next Roadmap

This roadmap assumes the comparator is now frozen for the tested scope and is no longer the main uncertainty source.

---

## Phase 1 — Freeze and separate claims

### Goal

Stop comparator uncertainty from leaking into framework claims.

### Tasks

1. Keep the hardening spec in the repo.
2. Keep the regression snapshot in the repo.
3. Separate three claim types in writing:
   - comparator-level claims
   - framework-level claims
   - open questions

### Deliverable

A short `CURRENT_STATUS.md` or equivalent that clearly states what is proven, what is tested, and what remains exploratory.

---

## Phase 2 — Tighten the framework core

### Goal

State the framework in a form that other people can read without reverse-engineering the implementation.

### Tasks

1. Write precise definitions for the core objects.
   - token
   - alias
   - sector
   - sector signature
   - compatibility class
   - path
   - equivalence
   - canonical form
2. State the semantic role of each structure.
3. Explicitly mark which collections are set-like and which are order-sensitive.
4. Write the precedence rules.
   - normalization
   - alias resolution
   - sector interpretation
   - deduplication
   - path handling

### Deliverable

A compact formal note, something like `FRAMEWORK_CORE_V1.md`.

---

## Phase 3 — Build a worked-example ladder

### Goal

Make the framework legible through examples instead of only rules.

### Tasks

Create examples at three levels.

#### Level A — tiny paper examples

- whitespace invariance
- alias fixed-point resolution
- duplicate flooding collapse
- boundary nonequivalence
- path normalization
- cycle rejection

#### Level B — mid-size structural examples

- one GHZ pair
- one W pair
- one Hybrid pair
- one non-equivalent near-miss

#### Level C — adversarial examples

- alias-chain trap
- duplicate trap
- path/container trap
- unsupported-shape safe rejection

### Deliverable

An `EXAMPLES.md` or short note collection that peers can test by hand.

---

## Phase 4 — Distinguish framework substance from comparator mechanics

### Goal

Avoid overclaiming.

### Tasks

For every major statement, label it as one of:

1. semantic definition
2. implementation choice
3. experimentally supported observation
4. open conjecture

### Why

This prevents the framework from looking stronger than the evidence really supports.

### Deliverable

A claims matrix table.

---

## Phase 5 — Expand invariance scope

### Goal

Push beyond GHZ/W/Hybrid without changing the frozen comparator lightly.

### Tasks

1. Add more families of structurally distinct examples.
2. Add near-boundary cases that are easy to confuse.
3. Look for classes where equivalence might genuinely fail.
4. Document whether failure is:
   - intended
   - implementation-level
   - genuinely framework-level

### Deliverable

`INVARIANCE_EXPANSION_PLAN.md` and corresponding tests/examples.

---

## Phase 6 — Formal semantics pass

### Goal

Move from implementation-guided intuition to framework-guided semantics.

### Tasks

1. Define equivalence formally.
2. Define canonicalization as a map or relation.
3. State invariants that should hold.
4. State where the framework differs from classical expectations, if anywhere.
5. Identify whether those differences are:
   - semantic innovations
   - representation choices
   - unresolved areas

### Deliverable

A more formal document, such as `SEMANTICS_NOTE_V1.md`.

---

## Phase 7 — Stress the framework itself, not just the comparator

### Goal

Now that representation-level noise is under control, test the framework's actual content.

### Tasks

1. Search for semantically meaningful counterexamples.
2. Construct pairs that are close under representation but differ structurally.
3. Search for nontrivial edge cases where equivalence may be ambiguous.
4. Ask whether the framework identifies distinctions classical treatments ignore, or vice versa.

### Deliverable

A `COUNTEREXAMPLES_AND_EDGE_CASES.md` file.

---

## Phase 8 — Peer-review-friendly presentation layer

### Goal

Make it reviewable by someone who was not present during development.

### Tasks

1. Produce a reverse-pyramid summary:
   - claim
   - evidence
   - examples
   - caveats
2. Keep implementation details in appendices.
3. Put hand-checkable examples near the front.
4. Keep open questions explicit.

### Deliverable

A forum/repo-facing writeup.

---

## Phase 9 — Tooling roadmap

### Goal

Support development without letting tooling define the semantics.

### Tasks

1. Keep regression tests frozen and automated.
2. Add a small example runner for hand-checkable cases.
3. Add seed-capturing fuzz harness output for reproducibility.
4. Add a change gate so normalization-order changes cannot slip in silently.

### Deliverable

A small maintenance/testing toolkit.

---

## Phase 10 — Long-range directions

These are the most plausible meaningful directions from here.

### Direction A — deeper invariance theory

Ask what classes of reparameterization the framework should preserve by principle, not only by experiment.

### Direction B — minimal axiomatization

Try to reduce the framework to the smallest clean set of axioms/definitions.

### Direction C — bridge to broader algebraic program

If you want to connect this back to your wider algebra/division-by-zero project, do it only after the local semantics here are stated cleanly.

### Direction D — negative results catalog

Collect cases where the framework should *not* identify two objects as equivalent. These are just as valuable as the positive examples.

---

## Recommended immediate next 30-day plan

### Week 1

- freeze docs in repo
- write `CURRENT_STATUS.md`
- write `FRAMEWORK_CORE_V1.md`

### Week 2

- build worked-example ladder
- add one GHZ, one W, one Hybrid by-hand example in polished form

### Week 3

- make claims matrix
- write edge cases and non-equivalence note

### Week 4

- prepare peer-facing summary
- decide whether next push is formal semantics, invariance expansion, or bridge to wider algebraic theory

---

## Blunt recommendation

Do not immediately chase bigger theory claims.

The strongest next move is:

1. freeze comparator
2. formalize core semantics
3. build hand-checkable examples
4. separate proven claims from conjectures
5. only then expand the framework outward

That gives you something reviewable rather than just something that currently works.
