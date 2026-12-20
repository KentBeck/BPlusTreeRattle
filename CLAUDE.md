# Working here

This is a B+ tree map in Rattle, proved correct. Before writing Rattle or AnTT, read the `rattle` and `antt` skills in anthropics/rattle (`skills/`), and `rattle/docs/GUIDE.md` there.

## How we work

- Small steps, test first. Each step leaves the build green: `bazel build //:bplustree` exits 0.
- Never weaken a contract, add `proved = False`, `unproved` or axioms to get a pass. Say which goal is open instead.
- The model is `specs.Map` (key → value, and size). Every public operation states what it does to it.

## Layout of the proofs

- `specs/Lib.antt`: the model (`Map`, `lookup`) and the order predicates (`Ascending`, `Above`, `Below`, `BelongsAt`).
- `proofs/Invariants.antt`: loop invariants and measures.
- `proofs/Lookups.antt`, `Sorted.antt`, `Leaf.antt`: lemmas on plain lists, by induction. `Leaf.antt` states each of `insert`'s cases as one theorem.
- `proofs/Lib.antt`: answers to the goals that the default tactic leaves, mostly by citing those theorems.

## Plan

1. One leaf: `new`, `len`, `get`, `insert`. (proved; `insert` doesn't yet promise what it does to `len`)
2. Leaves split when full; an internal node over leaves.
3. Any depth of internal nodes.
4. `remove`, with merging and borrowing.
5. Iteration in key order, and ranges.
6. Generic keys and values (`K: Ord`, `V`), then the API of `std::collections::BTreeMap`.
7. Performance against `BTreeMap`.
