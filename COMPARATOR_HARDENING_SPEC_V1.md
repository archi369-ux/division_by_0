# Comparator Hardening Spec v1

## Status

Frozen for the tested scope after passing:

1. baseline regression
2. full hostile regression
3. fuzz regression

## Purpose

The comparator decides whether two representations are semantically equivalent under the framework's canonicalization rules.

It must be robust against representational abuse while preserving real distinctions.

## Design goals

The comparator must:

- eliminate false mismatches caused by formatting or representation noise
- eliminate false matches caused by over-normalization
- resolve aliases consistently
- treat set-like compatibility classes as set-like
- canonicalize supported containers safely
- canonicalize paths separately from class membership
- fail safely on unsupported input shapes
- never hang on alias cycles

## Canonicalization pipeline

For scalar string-like tokens, canonicalization proceeds in this order:

1. string normalization
2. alias fixed-point resolution
3. sector interpretation / sector signature derivation
4. tagged canonical scalar emission

This order is mandatory.

### Critical precedence rule

**Alias resolution must occur before sector-id interpretation.**

If sector interpretation happens first, semantically equivalent alias-chain tokens can land in different canonical branches and produce false mismatches.

## Scalar canonicalization

Supported scalar classes:

- string
- integer
- float
- boolean
- null/None

Each scalar is emitted as a tagged canonical value, such as:

- `(\"str\", token)`
- `(\"int\", 1)`
- `(\"float\", 1.0)`
- `(\"bool\", True)`
- `(\"null\", None)`
- `(\"empty\", \"\")` when empty-string policy is explicit
- `(\"sector\", signature)` when sector interpretation applies

Tagged outputs prevent Python mixed-type ordering failures.

## Alias semantics

Aliases are resolved to fixed point.

Example:

`s_1 -> sector_1 -> alpha -> A`

Then canonicalization continues using the resolved token.

### Alias cycles

Cycles must never hang the comparator.

Required behavior:

- detect the cycle
- raise a safe diagnostic such as `alias cycle detected: a -> b -> c -> a`

## Compatibility-class semantics

Compatibility classes are treated as **set-like** collections unless explicitly specified otherwise.

Therefore:

- order is not semantic
- duplicates are not semantic
- representational multiplicity must not affect equality

### Required processing rule

For compatibility classes:

1. canonicalize each member fully
2. deduplicate
3. sort by canonical key
4. compare canonical outputs

Deduplication must happen **after** full normalization, not before.

## Container semantics

Supported general containers:

- list
- tuple
- set
- mapping/dict

For set-like comparison containers, canonicalization is recursive.

### Recursive rule

Container members must be canonicalized recursively before dedup/sort.

### Unsupported shapes

Unsupported shapes must fail safely with explicit diagnostics.

Raw interpreter exceptions leaking from internals are not acceptable.

## Path semantics

Path canonicalization is separate from compatibility-class canonicalization.

### Supported path forms

- string path such as `/A/B/C`
- string path with redundant separators such as `/A//B/C`
- list/tuple path such as `["A", "B", "C"]`

### Path normalization goals

- remove representational separator noise
- preserve semantic order when order is meaningful
- apply alias normalization to path components if supported

### Non-goal

Path components must not be blindly treated as unordered set-like class members.

## Safe failure contract

Allowed outcomes for hostile or unsupported inputs:

1. successful canonical comparison
2. explicit safe rejection with a clear diagnostic

Disallowed outcomes:

- naked `TypeError`
- naked `KeyError`
- unhashable crashes from internal misuse
- mixed-type sort crashes
- hangs/infinite loops

## Regression families frozen in scope

### Baseline

- GHZ baseline invariance
- W baseline invariance
- Hybrid baseline invariance

### Hostile deterministic families

1. whitespace abuse
2. case/typography abuse
3. alias chain
4. alias cycle
5. duplicate flooding
6. permutation attack
7. mixed container
8. nested container
9. scalar type contamination
10. null/empty
11. path label
12. boundary nonequivalence
13. full adversarial composition

### Fuzz scope

Mutation classes included:

- whitespace mutation
- alias substitution
- duplicate insertion
- permutation
- allowed container substitution
- path format mutation
- null/empty injection
- case/typography mutation where meaningful

## Claims supported by this frozen scope

The comparator is frozen for the tested scope only.

Supported claims:

- no observed false mismatches in the frozen test scope
- no observed false matches in the frozen test scope
- no observed hangs in the frozen test scope
- GHZ/W/Hybrid are stable under the tested baseline, hostile, and fuzz suites

Unsupported claims:

- universality beyond the tested scope
- correctness for arbitrary unsupported object shapes
- correctness for semantics not defined in this spec

## Change-control rule

Any future change to:

- normalization order
- alias handling
- sector interpretation precedence
- dedup semantics
- path semantics
- scalar tagging
- recursive container handling

must trigger at minimum:

1. the full deterministic hostile suite
2. baseline regression
3. focused fuzz rerun

## Minimal acceptance rule for future edits

No change is accepted unless it preserves:

- zero deterministic failures
- zero raw exceptions
- zero hangs
- zero unexplained fuzz failures
