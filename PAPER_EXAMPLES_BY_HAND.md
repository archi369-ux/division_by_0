# Paper Examples by Hand

These examples are intended to be checked without code.

---

## Example 1 — whitespace invariance

### Inputs

- `S_1`
- `  S_1  `
- `\tS_1\n`

### By-hand reasoning

1. Strip surrounding whitespace.
2. Each token becomes `S_1`.
3. Compare normalized outputs.

### Expected result

All three are equivalent.

---

## Example 2 — one-step bug vs fixed-point aliasing

### Alias map

- `s_1 -> sector_1`
- `sector_1 -> alpha`
- `alpha -> A`

### By-hand fixed-point resolution

#### Token 1

`s_1`

- step 1: `s_1 -> sector_1`
- step 2: `sector_1 -> alpha`
- step 3: `alpha -> A`

Final resolved token: `A`

#### Token 2

`alpha`

- step 1: `alpha -> A`

Final resolved token: `A`

### Expected result

`s_1` and `alpha` are equivalent after fixed-point resolution.

### Why this matters

If sector interpretation happens before alias fixed-point resolution, these can incorrectly diverge.

---

## Example 3 — alias cycle detection

### Alias map

- `a -> b`
- `b -> c`
- `c -> a`

### By-hand reasoning

Start from `a`:

- `a -> b`
- `b -> c`
- `c -> a`

We have returned to a previously seen token.

### Expected result

Do not keep resolving forever.
Reject with a cycle diagnostic.

---

## Example 4 — duplicate flooding should not change a set-like class

### Inputs

Class A:

- `{S_1}`

Class B as raw representation:

- `[S_1, S_1,  S_1 , sector_1, alpha, A]`

### Alias map

- `S_1 -> sector_1`
- `sector_1 -> alpha`
- `alpha -> A`

### By-hand reasoning

1. Normalize spacing.
2. Resolve aliases to fixed point.
3. Every element resolves to the same semantic representative.
4. Deduplicate because the class is set-like.

### Expected result

Class A and Class B are equivalent.

---

## Example 5 — permutation invariance for set-like compatibility classes

### Inputs

- `[A, B, C]`
- `[C, A, B]`
- `[B, C, A]`

### By-hand reasoning

If class membership is set-like, ordering carries no semantic content.

### Expected result

All three are equivalent.

---

## Example 6 — boundary nonequivalence must stay visible

### Inputs

- `[S_1, S_2]`
- `[S_1]`

### By-hand reasoning

Even after normalization and deduplication, the first class has two distinct members while the second has one.

### Expected result

Not equivalent.

---

## Example 7 — mixed scalar tags avoid accidental collapse

### Inputs

- `1`
- `"1"`
- `1.0`
- `True`
- `None`

### By-hand reasoning

These may look similar in loose reasoning, but they are not all the same semantic object.

A tagged representation keeps them distinct, for example:

- `("int", 1)`
- `("str", "1")`
- `("float", 1.0)`
- `("bool", True)`
- `("null", None)`

### Expected result

No accidental merging just because a programming language treats some of them similarly.

---

## Example 8 — path normalization is representation-invariant but order-aware

### Inputs

- `/A/B/C`
- `/A//B/C`
- `[A, B, C]`

### By-hand reasoning

1. Remove empty separators.
2. Read components in order.
3. Convert all supported path forms to the same ordered tuple.

### Expected canonical path

`(A, B, C)`

### Expected result

Equivalent.

### Contrast case

- `/A/C/B`

Expected canonical path:

`(A, C, B)`

Not equivalent to `(A, B, C)` if path order matters.

---

## Example 9 — nested supported containers can still reduce to the same set-like content

### Inputs

- `[A, [B, C]]`
- `[A, (C, B)]`

### By-hand reasoning

If the framework treats the nested collection as set-like content, then:

- `[B, C]` and `(C, B)` reduce to the same set-like canonical content
- outer class compares after recursive canonicalization

### Expected result

Equivalent, provided nested set-like semantics are declared.

---

## Example 10 — GHZ-style invariance template

This is a template rather than a claim about a single notation choice.

### Process to check by hand

1. Write two representations of the same GHZ object under allowed reparameterization.
2. Normalize token formatting.
3. Resolve aliases.
4. Canonicalize compatibility classes as set-like structures.
5. Canonicalize paths separately.
6. Compare canonical outputs.

### Expected result

If the reparameterization is semantics-preserving, the canonical forms match.

---

## Example 11 — W-style invariance template

Same procedure as GHZ.

### Expected result

Equivalent representations should collapse to the same canonical form.

---

## Example 12 — Hybrid-style invariance template

This is the important adversarial case.

### Process to check by hand

1. Take two Hybrid representations that differ by:
   - whitespace
   - alias substitution
   - duplicate inclusion
   - class reordering
   - path formatting noise
2. Normalize strings.
3. resolve aliases to fixed point.
4. canonicalize set-like classes recursively.
5. deduplicate.
6. canonicalize paths separately.
7. compare final canonical outputs.

### Expected result

Equivalent Hybrid representations match.

### Historical note

The earlier residual mismatch came from implementation ordering/normalization bugs, not from a demonstrated structural contradiction.

---

## Example 13 — safe rejection example

### Input

A path with unsupported nested dictionary component:

- `[A, {bad: shape}, C]`

### By-hand reasoning

If this shape is outside the declared supported path grammar, the comparator should not pretend equivalence.

### Expected result

Safe rejection with a clear diagnostic.
Not a crash.

---

## Example 14 — minimal hand-check protocol for reviewers

For any proposed equivalence, a reviewer can ask:

1. Are the differences only representational?
2. After whitespace/string normalization, what remains?
3. After fixed-point alias resolution, what remains?
4. Are compatibility classes set-like here?
5. If yes, did we deduplicate after full normalization?
6. Are paths being treated as ordered paths rather than unordered classes?
7. Do the final canonical forms match exactly?

If yes, treat as equivalent.
