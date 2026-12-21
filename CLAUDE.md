# Working here

This is a B+ tree map in Rattle, proved correct. Before writing Rattle or AnTT, read the `rattle` and `antt` skills in anthropics/rattle (`skills/`), and `rattle/docs/GUIDE.md` there.

## How we work

- Small steps, test first. Each step leaves the build green: `bazel build //:bplustree` exits 0.
- Never weaken a contract, add `proved = False`, `unproved` or axioms to get a pass. Say which goal is open instead.
- The model is the list of entries, `List (ℕ × ℕ)`, keys ascending. Every public operation states what it does to it.

## Layout of the proofs

- `specs/Lib.antt`: the model (`zip`, `find`, `put`, `grown`, `without`, `shrunk`, `between`), `lookup` on parallel lists, the order predicates (`Ascending`, `Above`, `Below`, `BelongsAt`), and the tree's: a node's model `Node` (`all`, `marks`, `size`), `Over`, `Under`, `Fenced`, `Stays`, `Splits`, `RoutesTo`.
- `proofs/Invariants.antt`: loop invariants and measures.
- `proofs/Lookups.antt`, `Entries.antt`, `Sorted.antt`, `Leaf.antt`, `Ranges.antt`: lemmas on plain lists, by induction. `Leaf.antt` states each case of `insert` and `remove` as one theorem about the entries.
- `proofs/Branch.antt`: lemmas on fenced children. `fenced-find`, `fenced-put` and `fenced-without` say the child that `route` picks answers for the whole branch; `fenced-set` and `fenced-split` say changing or splitting that child keeps the fences; `branch-stays-set` and `branch-stays-split` say the branch then stays inside its own parent's fences.
- A node's model is a record, not a tree: its entries, the separators below it (`marks`), and how many nodes are below it (`size`, the measure for recursion). Fences bound separators as well as keys, so a separator that moves up from a split still fits between its new neighbors. Keys are strictly below the upper fence; separators may equal it, since the fences may repeat.
- `split_branch` proves `Narrower`: any fence that held the branch holds its two halves and the separator between them. `stays-narrower` chains that with the child's `Stays`.
- `proofs/Lib.antt`: answers to the goals that the default tactic leaves, mostly by citing those theorems.

## Plan

The API: `new`, `len`, `is_empty`, `get`, `insert`, `remove`, `range`. Every step ends with `bazel build //:bplustree` passing.

### Decisions

- **The model is a sorted list of entries** (`(key, value)` pairs, keys strictly ascending), as Rattle's own `BTreeMap` is modeled. `get` is lookup in it, `len` is its length, and `range` is a filter of it, in order.
- **Correctness before balance.** First prove that the leaves, read in order, are the model's entries and that separators route searches. Occupancy and equal depth come later as a stronger invariant, with no change to any contract.
- **Boxed nodes, no arena, no leaf links.** `Box` children make proofs plain induction. In step 8 we built unproved prototypes (`bench/src/arena.rt`): nodes in `Vec`s named by index, leaves storing their rows in `Vec`s or inline arrays, and `range` going down the tree or along links between leaves. None beat the proved boxed tree on any operation, including ranges of 10,000, so none was proved.
- **`range` returned a `Vec` first.** Since step 9b it returns a cursor that lends entries, with std's iterator contract.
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
| `range(lo, hi)` | An iterator whose `next` lends the first entry with `lo ≤ key < hi` not yet lent, as `(&key, &value)`, and `None` once there are none. |

### Steps

| # | Step | Status |
|---|---|---|
| 0 | One leaf, modeled as sorted entries: `new`, `len`, `is_empty`, `get`, `insert` | Done |
| 1 | `remove` on one leaf, with its `len` promise | Done |
| 2 | `range` on one leaf | Done |
| 3 | A branch over leaves: `get` descends, `insert` splits a full leaf; `len` becomes a stored count | Done: `remove` also goes to one leaf, and `range` asks every leaf |
| 4 | Any depth: recursion with a size measure, splits move up, a new root | Done |
| 5 | `remove` on the tree, without rebalancing | Done in step 4 |
| 6 | `range` on the tree: start at `lo`'s leaf and stop past `hi` | Done: each branch routes `lo` and stops at the first separator not below `hi`; the fences show that the skipped children hold nothing in range |
| 7 | Balance: borrow, merge, shrink the root; occupancy and equal-depth invariants | Done. Nodes have a ghost `height`, and every branch's children are `Even`; `insert`/`remove` keep heights (`Tall`). After `remove`, `rebalance` merges an underfull child with a neighbour (`merge_nodes`: merge, then split again if too full, which does the work of borrowing), and `lift` shrinks the root. Every branch's children are `Full`: at least 32 entries or children each (4 until step 8), unless there is only one. |
| 8 | Speed: binary search, node size, the arena version, benchmarks against Rattle's `BTreeMap` | Done. 8a: `bench/` (`bazel run //bench -- [N]`). 8b: nodes hold 32 to 64. Measured on 1M shuffled keys, best of 5: size is the big lever (8 → 64 cut every operation by more than half), and linear search beats binary search at sizes 8 to 128, so the scans stay. 8c: `range` appends into one `Vec` that every node is passed (`found.new ≡ found.old ++ between ..`), instead of each node returning its own. 8e: `route` and leaf `get` count the items at most (below) the key with no early exit, which the compiler vectorizes; that needs the separators to be `Rising`, which the fences give. `get` went from 1.5 to 1.1 times `BTreeMap`'s time (`bench N get`). `search` keeps its early exit, which measured faster for `insert`, `remove` and `range`. 8d: the arena and linked leaves, tried both ways as prototypes, lost (see Decisions). Best of 5 on 1M shuffled keys, ns per operation, ours / `BTreeMap`: insert 151/114, get 139/79, range of 100 342/330, range of 10,000 27194/22933, remove 148/110. |
| 9 | Generic `K: Ord` and `V`; a cursor or iterator for `range` | 9a done: values have any type `V`, keys stay `u64`. `get` lends `Option<&V>`, `insert` moves the value in (`mem::replace` on a hit) and `remove` moves it out; `range` copies, so it needs `V: Copy` until 9b. Specs take `{V}`, and `Node` takes `V` explicitly. A generic type's invariants and `get`'s size measure are read with `V`'s reader, so Rattle asks for `X-is_parametric` and `impl-Node-V-get-size-settled`: `proofs/Shapes.antt` proves them with `together`, an induction over the mutual reader of `Node` and `Branch` (std's `Settled.by_induction` handles one type only), and `strip`, which erases values. No slowdown: interleaved best of 7, 1M keys, ours / `BTreeMap` ns: insert 187/132, get 157/129, range100 563/603, range10k 40962/33403, remove 172/145 (8e on the same run: 207/134, 194/142, 625/548, 42524/29165, 201/202). Next: 9b, a cursor for `range` that lends entries; 9c, keys `K: Ord + Clone`.9b, tried both ways as unproved prototypes (`bench N cursor`, sums of values over ranges, best of 3, 1M keys, three runs): a cursor that keeps a stack of the path took 240–308 ns per range of 100 and 17–25k per range of 10,000; one that keeps only the root and goes down again by last key + 1 took 320–403 and 25–34k; copying `range` 364–486 and 39–47k; `BTreeMap::range` 614–674 and 23–28k. The stacked cursor won and is proved: `BPlusTreeMap::cursor(lo, hi)` returns a `Range`, an `Iterator` whose model is `between 0 hi` over the rest of its leaf followed by its levels' `trail`. Each level holds slices of the separators and children after the child it is in, since a branch's model has no children. The `Range` invariant `Capped` says each level is `Fenced` and sits under the first separator of the level above it, and the leaf is under the innermost one. From `Capped`, `trail-past` (`proofs/Cursor.antt`) shows every key left on the stack is at least the innermost cap, which is above every leaf key; so `next` may stop at the first leaf key at or above `hi`. `cursor` proves its model is `between lo hi` of the map. `next` meets std's `YieldsFirstBy` contract: it lends the next leaf entry, or pops a level (skipping empty ones), pushes back the rest of it, and goes down the first child to its leftmost leaf. Mutation check: stopping at `key > hi` is refused. Proved cursor, same bench, three runs: 277–439 ns per range of 100 and 18.8–21.6k per range of 10,000; copying `range` 413–653 and 40–45k; `BTreeMap::range` 656–725 and 22.6–36k. Then `range` became the cursor, as `BTreeMap::range` is an iterator: the copying `range` (on `Leaf`, `Node`, `Branch` and the map), its `V: Copy` and its proofs are gone, and tests check `range` against `get`. Same bench, ten runs, sums over ranges, ours / `BTreeMap` ns: range100 263–456 / 419–786; range10000 18.4–33k / 9.3–41k, so short ranges are about twice as fast and long ones overlap, `BTreeMap` having the single best run. Next: 9c, keys `K: Ord + Clone`. |
| 10 | Nodes are pages of bytes; byte-string keys and values | In progress: see Step 10 below |

Tests check `len` after every `insert` and `remove`.

### Step 9c: keys of any `K: Ord + Clone`, std's way

What we found:
- A type invariant can't name `K-Ord.cmp`: a struct's bounds don't bring the trait into its ghost fields. So "keys ascend" and the fences can't stay type invariants. Rattle's `BTreeMap` keeps only shape facts as invariants and states every contract as "if `IsValid K-Ord.cmp self`, then …", with each operation keeping the map valid; `new` makes a valid one. We do the same (decided: std's way, over a trait that ranks keys into ℕ, which would refuse `String`).
- `Ord` carries its laws: `K-Ord.total : IsTotalOrder cmp`. Keys that are `Equal` need not be identical, so lookups find the key that ties with the one sought, as std's `lookup (cmp key)` does, and `insert` keeps the stored key.
- std's map is a B-tree, so its validity is only that the entries ascend. Ours is a B+ tree: separators are not entries and may outlive deleted keys, so validity must see them. A node's model is a summary without children, so it gains the tree's in-order walk, keys and separators tagged; valid means the walk ascends (key < later key, key < later separator, separator ≤ later key, separator ≤ later separator). A bridge lemma turns that into today's per-branch `Fenced`, so the proofs keep their shape.

Phases, each leaving the build green:
1. Order kit (`proofs/Order.antt`, done): the steps the proofs take, from core's `IsTotalOrder` lemmas, and `nat_cmp` agreeing with `<` and `≤`.
2. Specs over any order, keys still `u64` (done). How it's done: `specs/Keyed.antt` defines every spec over a record `Keys K` (`lt`, `le`, `ltb`, `leb`, `eqb`), and `specs/Lib.antt` defines each old name as the generic one at `nat_keys`, ℕ's order, which unfolds to the old definition, so the u64 proofs check unchanged. `proofs/Keys.antt` has `Laws O`, the order facts the proofs use (strict order, its closure, totality, and the tests agreeing with them), `nat_laws`, and derived steps (`ltb-of-lt`, `eqb-refl`, `eqb-sym`, …). A proof module `X` is ported by writing `XK` over `(L : Laws O)` and turning `X`'s lemmas into `XK`'s at `nat_laws`, signatures kept, so `proofs/Lib.antt` doesn't change. Done: specs, Sorted, Lookups, Entries, Leaf, Ranges, Branch, Cursor. `cmp_keys cmp` is the order of a comparison (an `Ord` type's `cmp`), and `cmp_laws` (`proofs/Order.antt`) proves its laws from core's `IsTotalOrder`, so every generic lemma holds for any `Ord` key. `grind` reads the laws in scope, so many steps need no hand-written order fact. Found on the way:
   - `put` on an equal key keeps the stored key, as std's `insert` does (for `u64` nothing changes).
   - Where a u64 lemma takes `k ≡ key` or `k ≢ key`, the generic one takes the stored key `k` and what `eqb` says; the u64 instance supplies `eqb-refl`.
   - `atleast-zero` stays a u64 fact: keys in general have no least one. The root's lower fence (`Fenced 0 …`) and the cursor's model (`between 0 hi`) lean on it, so for any order the root gets no lower fence and the cursor's model becomes the entries below `hi`.
   - The cursor's model is now `until hi` (the entries below `hi`), which for u64 is `between 0 hi`.
   Left for phase 4, as they follow the code: `Shapes` (the per-type parametricity proofs) and `Lib` (the goal answers).
3. Validity in the model (done): the tagged walk, `Valid`, and the bridge to `Fenced` and `Ascending`.
   - A node's model trades its bag of separators (`marks`) for `walk : List (Tag K)`, its in-order walk: a leaf's is `leaf_tag keys`, a branch's weaves its children's walks with `sep_tag`s, and `glue` joins two walks around a separator. `Over` and `Under` read the separators off the walk (`seps_in`).
   - `Valid O n = Walks O n.walk`: everything in the walk comes before everything after it, by the four rules above. `proofs/WalkK.antt` bridges both ways: `fenced-walk-from`/`-to` turn a valid branch walk into `Fenced` and `AllValid` children and back, `topfenced-walk-*` do the same for a root with no lower fence, and `valid-leaf`/`leaf-valid` relate a leaf's validity to `Ascending`.
   - The bridge needs the walk's keys to be the node's keys: `Coherent n = keys_in n.walk ≡ keys_of n.all`. A parent's model can't see inside its children, so coherence is a ghost type invariant on `Branch` (`AllCoherent children`), and every function that hands back a node ensures it is `Coherent`. It is order-free, so it stays a type invariant when keys go generic. `proofs/CoherenceK.antt` has the list facts (`set`, `take`, `drop`, `++`, a split); the goal answers are in `proofs/Lib.antt` under "Coherence".
   Tried both ways before phase 4 (Kent wants nodes to become opaque pages of bytes, with no pointers inside but a branch's children). Two unproved prototypes in `bench/src`, both checked against `BTreeMap<Vec<u8>, u64>` on 400,000 random operations: `ordtree.rt` keeps keys of any `K: Ord + Clone` in `Vec`s (with `Vec<u8>` keys a node holds a pointer per key); `pages.rt` keeps each node in a slotted 4 KiB page (slots of cell offsets, cells of length, key and value; branch separators cut to the shortest prefix that still divides the halves; fill counted in bytes; children in a `Vec` beside the branch's page). `bench N bytes`, keys `user/` and a number in random order, 1M keys, best of 3, three runs, ns: insert ord 673–974 / pages 762–919 / `BTreeMap` 527–775; get 953–1041 / 798–1139 / 854–1008; first 100 entries from a key 1261–1752 / 1136–1669 / 1394–1815; first 10,000 35–43k / 36–51k / 48–56k; remove 691–849 / 701–988 / 650–876. Timings overlap within this machine's noise. Memory differs: ord 61 bytes per entry plus an allocation per key, pages 33.
4. ~~Keys generic over `K: Ord + Clone`~~: replaced by step 10, byte pages (Kent's choice after the trial above). Phases 2 and 3 carry over: byte strings are one more key order.

### Step 10: nodes are pages of bytes

Goal: every node is a page of bytes, opaque from outside, with no pointers inside it but a branch's children. Keys and values are byte strings (a page can't hold a value of any type `V`, so 9a's generic values give way). Layout as in `bench/src/pages.rt`: slots of cell offsets in key order, cells of length, key and value growing down from the end, branch separators cut to the shortest prefix that still divides. Each sub-step leaves the build green:

- 10a (done). Byte-string order: keys are `List u8` under core's `list_cmp`, whose `IsTotalOrder` core proves (`list-total`), so `cmp_laws` gives its `Laws`. The separator lemma: the shortest prefix of `right` above `left` lies above `left` and at or below `right`. In the model a byte is a ℕ, so a key is `List ℕ` and the order is core's `text_cmp`: `bytes_keys` and `common`/`shortest` in `specs/Bytes.antt`, `bytes_laws`, `shortest-above` and `shortest-atmost` in `proofs/Bytes.antt`. Mutation check: a separator one byte shorter is refused.
- 10b. Fill by weight: today a node is full at 64 entries and short below 32. Pages fill by bytes, so the fill specs (`Full`, `Short`, `Pair`, `Grows`, `Merged`) and their proofs take a node's weight and the bounds as parameters; with weight = entry count the code doesn't change.
- Page size, measured on the unproved prototype (`bench N sizes PAD`; `LEAF` and `BRANCH` in `bench/src/pages.rt`, one build per size): 512 bytes to 32 KiB, 1M entries, 8-byte values, keys of 6 to 11 bytes and the same plus 64, three interleaved rounds. The machine was noisy (rounds of one size differ by up to 2.5 times), so only the large effects count. Lookups, inserts and removes don't separate from 1 to 8 KiB; 32 KiB is slower at all three, and with long keys 16 KiB is too. Long scans gain from bigger pages: first 10,000 entries, best round, short keys, 512 bytes 93 µs, 1 KiB 64, 2 KiB 58, 4 KiB 36, 8 KiB 24, 16 KiB 23. Bytes per entry: 41, 36, 34, then 33 from 4 KiB up. Leaves and branches of different sizes (4 KiB/1 KiB, 1 KiB/4 KiB) showed no clear gain. Kept at 4 KiB; 8 KiB is the other candidate, to settle in 10f on the proved tree. The proved `Page` passes the dev check at 8192 with only the constant changed (`PAGE` in the code and the spec, the first `top`, and the `fresh` lemmas).
- 10c (in progress). `Page`, proved on its own: a `Vec<u8>` whose model is its list of cells, decoded from the bytes, under a well-formedness invariant. `lower`/`route` (binary search over the slots), reading a key or value, `insert` at a position when it fits, `remove`, building from cells, `used`. Tests. Done so far, in `src/page.rt` with `specs/Page.antt` and `proofs/Page.antt`: `new`, `len`, `cmp_key` (compares a cell's key in place, byte by byte, without copying it), `lower` (binary search over the slots, to `BelongsAt` at the byte-string order), and the write primitives `wr` (two bytes) and `put` (copy a string in). The spec reads everything through `byte_at`: keys and values are `bytes_from`, and the cells are `map cell_of (slots …)`, so a write that touches no slot and no cell leaves the cells alone (`Same`), and inserting a slot is inserting into the list of slots. Then `insert_cell` (free function on the bytes): writes the cell just below `top`, moves the later slots up one (a loop, highest first), names the cell in slot `i` and updates the header; proved to keep `WellFormed`, insert `(key, value)` at `i` in the cells and keep the garbage. The proof is one spec-level lemma, `with-cell` in `proofs/PageWrite.antt`, over `with_cell` (the bytes after all the writes), built from frame lemmas: each write changes only a window (`Same`), and reads outside the window are unchanged. `rd` also ensures its result fits in two bytes (from the Vec's `All … (< 2^8)` range fact), so a slot read can be written back. Mutation checks: swapping `Less` and `Greater` in `cmp_at`, searching on `Greater` in `lower`, inserting at `suc i` in `with-cell`, and pointing the new slot at `t + 2` in `insert_cell`, are refused. Next: `Page::insert` (room check; compaction when the free gap is too small but garbage would make room), `remove`, `used`, reading a value, building from cells.
- 10d. Leaves become pages, keys and values byte strings through the tree; a leaf's weight is its bytes.
- 10e. Branches keep their separators in a page, cut short; a branch's weight is its bytes.
- 10f. Tests, the bench against `BTreeMap<Vec<u8>, Vec<u8>>`, docs.

### Risks

- Rebalancing (step 7) is most of the proof work.
- Very large functions can exceed AnTT's step limit: keep functions small.
- A full check takes about 6 minutes on 4 cores; check one function with `-- --only NAME`.
