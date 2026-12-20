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

The API: `new`, `len`, `is_empty`, `get`, `insert`, `remove`, `range`. Every step ends with `bazel build //:bplustree` passing.

### Decisions

- **The model is a sorted list of entries** (`(key, value)` pairs, keys strictly ascending), as Rattle's own `BTreeMap` is modeled. `get` is lookup in it, `len` is its length, and `range` is a filter of it, in order.
- **Correctness before balance.** First prove that the leaves, read in order, are the model's entries and that separators route searches. Occupancy and equal depth come later as a stronger invariant, with no change to any contract.
- **Boxed nodes first, an arena later, under the same contracts.** `Box` children make proofs plain induction. The arena (nodes in a `Vec`, sibling links between leaves) is the fast version, and must meet the same contracts.
- **`range` returns a `Vec` first.** Contracts about what iterators yield are mostly not provable in Rattle yet; a cursor or iterator comes later.
- **`len` is a stored count** once there is a tree, with the invariant that it equals the number of entries.

### Contracts

| Operation | Promise |
|---|---|
| `new()` | No entries. |
| `len()` | The number of entries, in constant time. |
| `is_empty()` | True exactly when `len()` is 0. |
| `get(k)` | The value at `k`, or `None`. |
| `insert(k, v)` | Returns the old value. Afterward `k` maps to `v` and every other entry is unchanged. `len` grows by one exactly when `k` was new. |
| `remove(k)` | Returns the removed value. Afterward `k` is gone and every other entry is unchanged. `len` shrinks by one exactly when `k` was there. |
| `range(lo, hi)` | The entries with `lo ≤ key < hi`, in ascending order. |

### Steps

| # | Step | Status |
|---|---|---|
| — | One leaf: `new`, `len`, `get`, `insert` on a key-to-value function model | Done; `insert` doesn't promise `len` |
| 0 | Switch the model to sorted entries; restate the leaf; `insert` promises `len`; add `is_empty` | |
| 1 | `remove` on one leaf, with its `len` promise | |
| 2 | `range` on one leaf | |
| 3 | A branch over leaves: `get` descends, `insert` splits a full leaf; `len` becomes a stored count | |
| 4 | Any depth: recursion with a size measure, splits move up, a new root | |
| 5 | `remove` on the tree, without rebalancing | |
| 6 | `range` on the tree | |
| 7 | Balance: borrow, merge, shrink the root; occupancy and equal-depth invariants | |
| 8 | Speed: binary search, node size, the arena version, benchmarks against Rattle's `BTreeMap` | |
| 9 | Generic `K: Ord` and `V`; a cursor or iterator for `range` | |

Tests check `len` after every `insert` and `remove`.

### Risks

- Rebalancing (step 7) is most of the proof work.
- The arena (step 8) may need proofs by hand. The boxed tree is the fallback.
- Very large functions can exceed AnTT's step limit: keep functions small.
- A full check takes about 6 minutes on 4 cores; check one function with `-- --only NAME`.
