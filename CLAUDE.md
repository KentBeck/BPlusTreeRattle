# Working here

This is a B+ tree map in Rattle, proved correct. Before writing Rattle or AnTT, read the `rattle` and `antt` skills in anthropics/rattle (`skills/`), and `rattle/docs/GUIDE.md` there.

## How we work

- Small steps, test first. Each step leaves the build green: `bazel build //:bplustree` exits 0.
- Never weaken a contract, add `proved = False`, `unproved` or axioms to get a pass. Say which goal is open instead.
- There are two maps: byte strings to byte strings (`src/lib.rt`), and `u64` keys to any `V` (`src/numbers.rt`). The model of each is the list of entries, `List (List ℕ × List ℕ)` or `List (ℕ × V)`, keys ascending. Every public operation states what it does to it.

## Layout of the proofs

- `specs/Keyed.antt`: every spec of the tree, for keys in any order `Keys K` and nodes weighed any way `Fill K V`: the model (`find`, `put`, `grown`, `without`, `shrunk`, `between`, `until`), the order predicates (`Ascending`, `Above`, `Below`, `BelongsAt`), and a node's model `Node` with `Over`, `Under`, `Fenced`, `Stays`, `Splits`, `RoutesTo`. `specs/Lib.antt` gives them their names at byte strings and `page_fill`, and `specs/Numbers.antt` at `nat_keys` (ℕ's order) and `counts` (16 entries or children at least, and up to 63); contracts use those, as `specs.X` and `specs.numbers.X`.
- `specs/Heads.antt`: what a page's heads are, and what they say of its keys.
- `specs/Bytes.antt`, `Page.antt`, `Leaf.antt`, `Seps.antt`: byte-string order, a page's layout and weights, a leaf, a branch's separators.
- `proofs/Invariants.antt`: loop invariants and measures; those of `numbers` are in `proofs/Invariants/Numbers.antt`, re-exported there. Goals of `src/numbers.rt` start with `numbers-`.
- `proofs/SortedK.antt`, `EntriesK.antt`, `RangesK.antt`, `BranchK.antt`, `CursorK.antt`, `WalkK.antt`, `CoherenceK.antt`: lemmas over any order with its `Laws`, by induction. The goal answers pass `bytes_laws` (imported as `laws`), and `page_fill` where a lemma weighs nodes.
- `proofs/BranchK.antt`: lemmas on fenced children. `fenced-find`, `fenced-put` and `fenced-without` say the child that `route` picks answers for the whole branch; `fenced-set` and `fenced-split` say changing or splitting that child keeps the fences; `branch-stays-set` and `branch-stays-split` say the branch then stays inside its own parent's fences.
- `src/slots.rt`, `src/row.rt`, `src/keys.rt`: the rows that the `u64` map's nodes are made of. `slots` shifts and deals `Slot`s; `Row<T>` is a list of up to 64 items, `Keys` one of `u64`s whose unused slots hold the largest number, with the search. Contracts see both as lists. Specs in `specs/Row.antt`; proofs in `proofs/Slots.antt`, `Rows.antt`, `KeyRows.antt` and `KeysGoals.antt`.
- `proofs/Numbers/`: the map from `u64` keys. `Lookups`, `Entries`, `Sorted`, `Leaf`, `Ranges`, `Branch` and `Cursor` are the `K` lemmas at `nat_laws`; `Insert`, `Split` (a leaf that splits), `Absorb` (two neighbours made one, or dealt out again), `Quick` and `Goals` answer its goals, with `Shares` and `Deals` on what dealing out a row gives and `Cut` on cutting a cursor's leaf at `hi`; `Shapes` shows that its invariants don't depend on the values' type. `LookupsK` and `LeafK`, on leaves kept as two parallel lists, serve only this map, as do the lemmas named `zip-…` and `…-first`.
- `docs/get-after-insert.md`: a proof told in words, for people, with a table of the names it stands on. Keep that table right when a name changes. `find-put-same` and `find-put-other` in `proofs/EntriesK.antt` are its last step; no goal uses them.
- `proofs/Cells.antt`: what a leaf does to its list of entries.
- Goal answers, by what they are about: `Nodes`, `Split` (`divide`), `Settle` (`settle` and a branch's `insert` and `remove`), `Merge` and `Scan` for `src/lib.rt`; `LeafPage` for `src/leaf.rt`; `Seps` for `src/seps.rt`; `Page`, `Page*` and `Moves` for `src/page.rt`; `HeadsGoals` for `src/heads.rt` and what `src/page.rt` does with heads, over the lemmas in `Heads`. `proofs/Lib.antt` only lists the modules and the default tactic.
- A node's model is a record, not a tree: its entries, the separators below it (`marks`), and how many nodes are below it (`size`, the measure for recursion). Fences bound separators as well as keys, so a separator that moves up from a split still fits between its new neighbors. Keys are strictly below the upper fence; separators may equal it, since the fences may repeat.
- `divide` proves `Fits`: any fence that held the branch holds its two halves and the separator between them. `narrower-fits` and `stays-fits` chain that with what happened to the children before.
- When a branch's separators split, its children stay together until `divide`. Until then contracts speak of `specs.seps.whole seps split`: all the separators, as if one page held them.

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

Goal: every node is a page of bytes, opaque from outside, with no pointers inside it but a branch's children. Keys and values are byte strings (a page can't hold a value of any type `V`, so 9a's generic values give way). Layout as in `bench/src/pages.rt`: slots of cell offsets in key order, cells of length, key and value growing down from the end (10h packs the values apart from the keys), branch separators cut to the shortest prefix that still divides. Each sub-step leaves the build green:

- 10a (done). Byte-string order: keys are `List u8` under core's `list_cmp`, whose `IsTotalOrder` core proves (`list-total`), so `cmp_laws` gives its `Laws`. The separator lemma: the shortest prefix of `right` above `left` lies above `left` and at or below `right`. In the model a byte is a ℕ, so a key is `List ℕ` and the order is core's `text_cmp`: `bytes_keys` and `common`/`shortest` in `specs/Bytes.antt`, `bytes_laws`, `shortest-above` and `shortest-atmost` in `proofs/Bytes.antt`. Mutation check: a separator one byte shorter is refused.
- 10b (done). Fill by weight. `Fill K V` in `specs/Keyed.antt` says how a tree weighs its nodes: the weight of a leaf's entries, the weight of a branch (from its separators and its number of children), `low` (what a node below a branch weighs at least) and `slack` (what one removal takes at most). The fill specs (`Enough`, `Near`, `Full`, `Short`, `Pair`, `Grows`, `Loses`, `Merged`), `leaf_node`, `branch_node` and their proofs in `BranchK`, `CursorK` and `WalkK` take it as a parameter. The tree uses `counts` (entries and children, 32 and 1), so its code is unchanged. What bytes needed beyond new numbers:
   - Two short nodes needn't weigh enough together (31 + 31 did), so `Pair` says the two do: the neighbour of a short node is not short. `Merged` with no split says at least the sum, not equal to it, since a branch also takes the separator.
   - "At least 2 children" came from the count. It is now a law of the weight, `FillLaws.parted` in `proofs/Fill.antt`: a branch within the slack of enough has a separator. So the merge functions require `Near` where they required `2 ≤ fill`.
   - `page_fill` in `specs/Page.antt` is the weight by bytes: `low` 1024, `slack` `LARGEST` = 1020, the most one cell may take with its slot (key and value of up to 1014 bytes together). It keeps the law. Lemmas on splitting cells at half their weight (since replaced by `dealt-halves` and `share`, which prove it of the code) showed that 1020 is the largest that works: 1021 is refused.
   - Mutation checks, all refused: slack 0, `low` 33, `Pair`'s or `Merged`'s sum one lower, `LARGEST` 1021, `page_fill.low` 1020.
   - For 10d: setting a key to a shorter value makes a leaf lighter, so `Grows` fails there as it stands; either remove the old entry first, or rebalance after an insert too. And the tree must say what it does with an entry larger than `LARGEST`.
- Page size, measured on the unproved prototype (`bench N sizes PAD`; `LEAF` and `BRANCH` in `bench/src/pages.rt`, one build per size): 512 bytes to 32 KiB, 1M entries, 8-byte values, keys of 6 to 11 bytes and the same plus 64, three interleaved rounds. The machine was noisy (rounds of one size differ by up to 2.5 times), so only the large effects count. Lookups, inserts and removes don't separate from 1 to 8 KiB; 32 KiB is slower at all three, and with long keys 16 KiB is too. Long scans gain from bigger pages: first 10,000 entries, best round, short keys, 512 bytes 93 µs, 1 KiB 64, 2 KiB 58, 4 KiB 36, 8 KiB 24, 16 KiB 23. Bytes per entry: 41, 36, 34, then 33 from 4 KiB up. Leaves and branches of different sizes (4 KiB/1 KiB, 1 KiB/4 KiB) showed no clear gain. Kept at 4 KiB; 8 KiB is the other candidate, to settle in 10f on the proved tree. The proved `Page` passes the dev check at 8192 with only the constant changed (`PAGE` in the code and the spec, the first `top`, and the `fresh` lemmas).
- 10c (done). `Page`, proved on its own: a `Vec<u8>` whose model is its list of cells, decoded from the bytes, under a well-formedness invariant. `lower`/`route` (binary search over the slots), reading a key or value, `insert` at a position when it fits, `remove`, building from cells, `used`. Tests. Done so far, in `src/page.rt` with `specs/Page.antt` and `proofs/Page.antt`: `new`, `len`, `cmp_key` (compares a cell's key in place, byte by byte, without copying it), `lower` (binary search over the slots, to `BelongsAt` at the byte-string order), and the write primitives `wr` (two bytes) and `put` (copy a string in). The spec reads everything through `byte_at`: keys and values are `bytes_from`, and the cells are `map cell_of (slots …)`, so a write that touches no slot and no cell leaves the cells alone (`Same`), and inserting a slot is inserting into the list of slots. Then `insert_cell` (free function on the bytes): writes the cell just below `top`, moves the later slots up one (a loop, highest first), names the cell in slot `i` and updates the header; proved to keep `WellFormed`, insert `(key, value)` at `i` in the cells and keep the garbage. The proof is one spec-level lemma, `with-cell` in `proofs/PageWrite.antt`, over `with_cell` (the bytes after all the writes), built from frame lemmas: each write changes only a window (`Same`), and reads outside the window are unchanged. `rd` also ensures its result fits in two bytes (from the Vec's `All … (< 2^8)` range fact), so a slot read can be written back. Mutation checks: swapping `Less` and `Greater` in `cmp_at`, searching on `Greater` in `lower`, inserting at `suc i` in `with-cell`, and pointing the new slot at `t + 2` in `insert_cell`, are refused. Then `Page::insert(i, key, value) -> bool`, whose contract says it is true exactly when the entry fits (`Fits`: header, weights and the new entry within a page), and that false changes nothing; when the free gap is too small but the garbage makes up for it, it compacts first. `compact` copies the cells into `fresh` bytes through `insert_cell`, slicing them straight out of the old bytes (`between-bytes`: a slice is `bytes_from`), and leaves no garbage. Proofs in `proofs/PageInsert.antt`. Refused mutations: giving up without compacting, compacting to an empty page, counting 7 bytes of overhead for 6, and copying the key as the value. Unit tests for the page are in `src/page.rt`; tests are proved too, so they `assert!` the preconditions they need. Then `remove_cell` and `Page::remove(i)`: moves the later slots down one (lowest first), adds the cell's bytes to the garbage, and lowers the count; proved to keep `WellFormed` and leave `remove_at cells i`. Same shape as the insert: one lemma, `without-cell` in `proofs/PageRemove.antt`, over the bytes after all the writes. Refused mutations: starting the loop at `i + 1`, copying a slot onto itself, and recording only this cell's size as the garbage. A test fills a page, removes a cell and inserts again, so `insert` compacts at run time. Then the rest: `key(i)` and `value(i)` lend slices straight from the page, with no copy; `used()` is the header plus the live cells' weight; `route` is the branches' search (`RoutesTo` at the byte-string order); `append(other, from, to)` copies a run of another page's cells after this one's, when they fit. `append` is what splits, merges and builds will use; it goes through `insert`, so its proof is about lists of cells, not bytes. Proofs in `proofs/PageRead.antt` and `proofs/PageAppend.antt`. Refused mutations: `route` comparing with `Less`, `used` reading the wrong garbage field, `value` reading its length from the wrong place, `append` inserting at 0. Ten page tests, one of which runs `lower` and `route` (the prover works out that its small page's keys ascend).
- 10d. Leaves become pages, keys and values byte strings through the tree; a leaf's weight is its bytes. In two parts, as with `Page`:
   - Kent's choice: an entry too large for a leaf (key and value over 1014 bytes together, `specs.leaf.Small`) is forbidden by `insert`'s contract, not reported at run time.
   - 10d-1 (done). `Leaf` over one `Page`, proved on its own in `src/leaf.rt`, not used by the tree yet: `new`, `len`, `weight`, `get`, `insert`, `remove`, `absorb` (merge, splitting again if one page can't hold both). Specs in `specs/Leaf.antt`, list facts in `proofs/Cells.antt`, goals in `proofs/LeafPage.antt`. All `#[total]`. A page can't hold one entry too many and then split, so `insert` itself splits: `place` deals the cells, the new one in its place, to two fresh pages in order (`deal`, `deal_one`), the left one until it weighs half, and `absorb` uses the same routine. `dealt-halves` proves both pages weigh enough (1024 bytes). `absorb` requires the two leaves to weigh at most `PAGE` + 1024 together, which holds when one of them is short; with two full leaves a cut at half could overshoot a page. `Page::used` now also promises at most `PAGE`. Mutation checks, all refused: the left page filled to 8 bytes less than the goal, or one cell past it; the second deal starting at 0; a goal of a third in one of `absorb`'s deals, or a fifth in `place`.
   - 10d-2 (done). The tree uses it: keys and values are byte strings throughout, so `V` went, and with it the `u64` instances of the lemmas, `Shapes` and the `is_parametric` answers.
      - The bottom fence 0 became the empty string (`nil-atmost`). Separators stay a `Vec<Vec<u8>>` until 10e, and `route` now halves them instead of scanning.
      - `tree_fill` weighs leaves by bytes and branches by children under one `low` of 1024: a branch with n separators weighs 34 * n, so 31 separators (32 children) weigh 1054, 30 weigh 1020, none weigh 0, and losing one is within the slack.
      - Overwriting with a shorter value makes a leaf lighter, so `insert` rebalances the child when it didn't split, as `remove` does. Removing the old entry first would mean two descents.
      - `merge_children` and what it calls require that one of the two nodes is light (`OneLight`): two full leaves could be more than two pages hold after a cut at half.
      - Tests: the old ones on numbers kept as eight bytes, plus string order, shorter values merging leaves, entries of exactly 1014 bytes, and 30,000 random operations on entries of many lengths against `BTreeMap<Vec<u8>, Vec<u8>>`. Mutation checks, all refused: `insert` rebalancing the wrong child, `rebalance` testing the wrong child, `route` and `range` comparing backwards, `range` skipping an entry, a branch split unevenly, `is_light` one byte short.
      - Speed against `BTreeMap<Vec<u8>, Vec<u8>>` with 8-byte keys and values, 200,000 keys, single noisy runs: insert about even, get 10 to 15% slower, remove 40 to 50% slower, ranges of 100 40% faster, ranges of 10,000 about even. `BTreeMap<u64, u64>` is 3 to 7 times faster on point operations than either.
- 10e (done). Branches keep their separators in a page, cut short; a branch's weight is its bytes, by `page_fill`, so `tree_fill` and the count of 64 children went.
   - A leaf's separator is the shortest string above its last key and at most the next leaf's first (`divider` in `src/leaf.rt`, over `shortest` in `src/page.rt`).
   - `Seps` in `src/seps.rt`: one `Page` whose cells have empty values, with that as an invariant. Its model is the list of separators. `insert` and `merge` split around the middle separator when a page can't hold them all; they share the cells out with the leaves' routine (`share`), and then take the last one of the lower page up (`pop`).
   - **A branch can split on `remove`.** When a merge below swaps a separator for a longer one, a full page overflows. Keeping room for that would have cost a smaller largest entry (about 680 bytes) or emptier branches, so instead `remove` returns a split upward as `insert` does, and the root can grow on a `remove`. No public contract changed.
   - `settle` finishes any change to a child: its new half goes in, or it is rebalanced, and then `divide` splits the children where the separators split. `insert` and `remove` on a branch are now that one call after the descent.
   - A cursor's `Rung` keeps the branch's `Seps` and the children left; the separators left are the last ones, as many as the children (`last_rung`).
   - Tests: `Seps` on its own, and 20,000 random operations on keys of 1000 bytes that differ in the last one, mixed with keys of two bytes; it asserts that some removal splits a branch. Mutation checks, all refused: children divided one off, a new or resplit separator in the wrong place, `is_light` at half, `range` skipping a child, a root split dropped on `remove`, the wrong neighbour merged, `Seps` splitting at a third, `merge` losing a separator, `pop` taking the first.
   - Speed before and after (8-byte keys and values, 200,000 keys, best of eight interleaved runs, ns): insert 346 and 358, get 302 and 314, remove 353 and 416, range of 100 791 and 748, range of 10,000 63,450 and 55,759. The unchanged `BTreeMap<Vec<u8>, Vec<u8>>` moved by up to 1.6 times between the two builds, so none of these differences is established. Long keys are not measured yet (10f).
- 10f (done). Long keys measured, the page size settled, tests, docs.
   - `bench N strings PAD front|back` (`bench/src/strings.rt`) times keys of 8 + PAD bytes against `BTreeMap<Vec<u8>, Vec<u8>>`, the bytes that differ first or last, with keys made before the clock starts. `bench N fill-ours|fill-std PAD front|back` only fills one map, to measure its memory from outside.
   - It showed that keys with a shared prefix cost over twice `BTreeMap`'s time: `cmp_key` compared byte by byte. It now compares slices with core's `cmp`, which does it in one operation; `cmp_at`, its loop invariant and about 130 lines of proof went, and `cmp_key` needs no answer by hand. `compare` is `#[inline(always)]`: with two callers it stopped being inlined, and every operation got slower.
   - Results, ns, best of 12 interleaved runs at 100,000 keys and of 3 at 1M, 8-byte values, ours / `BTreeMap`. An identical copy of one build differed by up to 6%.

     | | 8-byte keys, 100,000 | 72-byte keys, shared prefix, 100,000 | 8-byte keys, 1M | 72-byte keys, shared prefix, 1M |
     |---|---|---|---|---|
     | insert | 262 / 263 | 496 / 418 | 485 / 726 | 1454 / 1162 |
     | get | 231 / 221 | 458 / 436 | 547 / 973 | 1497 / 1150 |
     | remove | 267 / 224 | 502 / 393 | 662 / 885 | 1346 / 1085 |
     | range of 100 | 568 / 733 | 1720 / 1285 | 1137 / 2691 | 4043 / 2789 |
     | range of 10,000 | 39,510 / 30,938 | 132,039 / 29,908 | 95,309 / 127,144 | 384,794 / 82,352 |

   - Memory per entry at 1M to 2M keys, ours / `BTreeMap`: 8-byte keys 32 / 100 bytes, 72-byte keys 132 / 214.
   - Page size, tried both ways on the proved tree (8 KiB is fully proved with only constants changed: `PAGE`, the first `top`, and 1024, 1020, 1014 and what follows from them doubled). At 1M keys 8 KiB scans 18 to 23% faster, but with 72-byte keys inserts, gets and removes are 13 to 27% slower; memory differs by 1 to 5%. **Kept at 4 KiB.**
   - Weakest spot: long scans over long keys, over four times `BTreeMap`'s time. `next` compares every key with `hi`. Comparing a leaf's last key once on entering it avoids that: done in 10g.
   - Tests: ranges between any two bounds, over keys that share 40 bytes and then take every byte value. Mutation checks, all refused: `compare` swapped, `cmp_key` on the wrong key or on the value.

- 10g (done). Speed. Three steps, each proved, with the map's contracts unchanged.
   - Heads (`src/heads.rt`): beside its bytes a page keeps four bytes of each key, after the first `skip`, which the keys share. A search halves those with no branch, looks at the cell guessed, then its neighbour, and halves the page only if both are wrong. They are outside a page's model, and no contract spoke of them until 10j: `pick` kept any guess within the cells left. One key that doesn't share the prefix makes `skip` shorter for its whole page.
     - So the proofs accepted heads that were wrong, and the test `guesses_stay_right` was what guarded them (10j proves them right). Four such mutations, all caught by it and by nothing else: a head put in the wrong place, one never removed, bytes read backwards, `last` one high.
   - The cut: `Range` keeps `end`, where its leaf's keys reach `hi`, found by `Leaf::until` from the last key alone when that is in range. `next` compares no keys. The invariant `cut` is `Cut` in `specs/Lib.antt`; its lemmas are in `proofs/Scan.antt`.
   - Moves: slots, keys and values are copied with `copy_within` and `clone_from_slice`, not in loops. `shift`, `unshift` and `overwrite` still say what happens slot by slot and byte by byte, and `proofs/Moves.antt` shows that one copy does it. The slots need every byte to be below 256, which comes from the bytes' type. (10h defines `shift` and `unshift` as the copy, and that need is gone.)
   - Results, ns, best of 15 interleaved runs at 100,000 keys and of 4 at 1M, before / now / `BTreeMap`:

     | | 8-byte keys, 100,000 | 72-byte keys, shared prefix, 100,000 | 8-byte keys, 1M | 72-byte keys, shared prefix, 1M |
     |---|---|---|---|---|
     | insert | 264 / 157 / 283 | 481 / 323 / 437 | 429 / 308 / 598 | 1037 / 670 / 894 |
     | get | 213 / 89 / 203 | 420 / 209 / 431 | 400 / 275 / 659 | 1164 / 541 / 1038 |
     | remove | 274 / 177 / 223 | 477 / 326 / 376 | 473 / 394 / 617 | 1093 / 712 / 975 |
     | range of 100 | 552 / 412 / 697 | 1676 / 1156 / 1219 | 705 / 801 / 2006 | 3227 / 2530 / 2686 |
     | range of 10,000 | 38,658 / 25,517 / 32,132 | 125,409 / 55,294 / 29,927 | 50,313 / 54,259 / 100,394 | 285,145 / 186,794 / 78,354 |

   - At 1M, ranges over 8-byte keys gained nothing: the wait is for memory, not for comparisons. 80-byte keys that differ first, 100,000: insert 398 / 252 / 306, get 290 / 175 / 342, remove 373 / 286 / 287, range of 100 1118 / 997 / 1056, of 10,000 74,053 / 56,531 / 25,207.
   - Memory of the whole process at 1M entries, before / now / `BTreeMap`, MB: 41 / 46 / 107 with 8-byte keys, 135 / 143 / 213 with 72-byte ones.
   - Tried and dropped: reading the next leaf ahead (no steady gain), and giving the heads their room at once.
   - Weakest spot then (closed in 10h): long ranges over long keys, about twice `BTreeMap`'s time. A page keeps each value next to its key, so a scan that wants values pulls the keys through the cache too.
   - Refused mutations, 12: slots moved one short or to the wrong place; `seek` that keeps a cell it has ruled out or says "not found"; `lower` that doesn't step past a cell; `pick` past the end; `range` and `next` going on past a cut leaf, `next` with no cut or stopping one early; `until` that takes a last key equal to `hi`, or looks at the first key.
   - The `u64` map's code is untouched. In these builds its sum of 10,000 at 100,000 keys reads 10% slower (5843 and 6489), with the same instructions, starting at another place in a cache line; at 1M it is level. Differences of that size between two builds need this check.

- 10h (done). Long ranges over long keys, in two steps, each proved, with the maps' contracts unchanged.
   - Done and proved: `next` asks the parent's separator first (`Seps::reached`). If the separator after a child is at most `hi`, every key of the child is below `hi`, and its leaf's last key isn't read. The loop's flag `whole` carries that down, with the invariant that the node is then `Under` `hi`.
     - By itself it gains little: 10% on ranges of 10,000 short keys in the prototype, 3 to 6% in best times, with no gain in medians, in a noisier sitting of the proved one. It is what lets packed values draw level, below.
     - Refused mutations, 5: a comparison the wrong way, the wrong separator, the wrong count of children, `whole` without asking in `next` and in `range`.
   - `bench strings` reads only values. With keys read too (unproved builds, a one-line change to `sum` in `bench/src/strings.rt`), 72-byte keys, 100,000, ranges of 10,000, best and median of 9: 52,144 and 65,980, `BTreeMap` 70,576 and 78,976. So only a caller that ignores the keys sees the gap.
   - Layouts tried, unproved, 72-byte keys, 100,000, values only, best and median of 9 in one sitting, ns:

     | | range of 100 | range of 10,000 |
     |---|---|---|
     | as now, before the separators | 1038, 1324 | 60,151, 66,241 |
     | separators asked | 1068, 1366 | 59,434, 71,994 |
     | lengths in the slot, value before key, separators asked | 967, 1128 | 47,634, 58,976 |
     | values packed together | 878, 907 | 38,978, 41,815 |
     | values packed together, separators asked | 767, 815 | 29,612, 34,730 |
     | `BTreeMap` | 1220, 1382 | 27,350, 33,830 |

   - **Kept: packed values** (Kent said "prove packed values"). Keys grow down from the end of the page; values grow up, side by side, from a line set when the page is compacted; slots grow up to the line. A slot is four numbers of 12 bits: where the key starts, its length, where the value starts, its length. The table's prototype had slots of 8 bytes; with 12-bit numbers an entry still takes 6 bytes more than its key and value, the header is still 8 bytes, and the limit is still 1014.
     - The line: when either gap is too small and the entry fits, `compact` rebuilds the page with a line from `line_for`, which leaves room for as many slots as there is room for more cells of the same average size. A page filled with cells of 10 and 8 bytes moves its line at most twice. No contract speaks of it; the test `equal_cells_move_the_line_seldom` does.
     - Proofs: `Page`'s model, weight and public contracts are as before, so nothing outside the page changed. `proofs/PageBytes.antt` has the lemmas on bytes: what a write or a block copy changes, and what 12-bit pairs read back as. `shift` and `unshift` are now defined as one block copy, and `shift-slots` and `unshift-slots` say what that does to slots. The heart is `with-cell`, `without-cell` and `room-next`.
     - Results, ns, before / now / `BTreeMap`, best of 25 interleaved runs at 100,000 keys and of 3 at 1M:

       | | 8-byte keys, 100,000 | 72-byte keys, shared prefix, 100,000 | 72-byte keys, differing first, 100,000 | 8-byte keys, 1M | 72-byte keys, shared prefix, 1M |
       |---|---|---|---|---|---|
       | insert | 164 / 179 / 293 | 350 / 351 / 468 | 253 / 281 / 310 | 310 / 338 / 597 | 712 / 743 / 1004 |
       | get | 90 / 94 / 234 | 208 / 207 / 433 | 161 / 166 / 352 | 253 / 301 / 688 | 532 / 530 / 1064 |
       | remove | 187 / 193 / 222 | 329 / 345 / 383 | 269 / 302 / 303 | 402 / 417 / 567 | 782 / 819 / 926 |
       | range of 100 | 429 / 401 / 752 | 1093 / 822 / 1236 | 919 / 669 / 1059 | 771 / 808 / 1765 | 2543 / 1413 / 2875 |
       | range of 10,000 | 24,094 / 24,530 / 32,418 | 57,449 / 32,484 / 29,798 | 56,374 / 26,946 / 26,665 | 51,078 / 51,252 / 76,858 | 204,385 / 81,519 / 86,115 |

     - Costs: inserts up to 11% and removes up to 12% slower, most where long keys differ first, and gets of 8-byte keys at 1M 19% slower in the best of 3 runs. Memory is the same, 46 and 143 MB at 1M.
     - A caller that reads the keys too gains nothing, and the lead there is gone: ranges of 10,000 at 100,000 keys, best and median of 9 (the prototype, reading keys), 61,753 and 82,054 against 73,360 and 83,748 with a shared prefix, 68,826 and 81,500 against 66,850 and 73,098 with keys that differ first.
     - Refused mutations, 14: a 12-bit number written or read wrong, a key or a value put one place off, slots not moved, garbage that forgets the value, the end not moved, each of the two gaps checked one short, a page refused one byte early, `line_for` with the wrong count or too far, `compact` that leaves out a cell, and a fresh page whose values start past the line.
     - Not tried then: setting the line in place, with no new page, when a page has no cells. 10i does it.
- 10i (done). Writes of long keys, in two steps, each proved, with the maps' contracts unchanged.
   - Where the time went (`perf`, 100,000 keys of 72 bytes that differ first). `remove`: a tenth in putting an empty leaf in the root's place for the time of the removal, which allocates and clears 4 KiB each time, and a fifth in rebuilding pages when nodes merge. `insert`: about 28% in the page code, 30% in `leaf::seek`, 7% in the kernel clearing pages, and most of the rest waiting for memory.
   - **The root stays in place.** `BPlusTreeMap::remove` swaps the root out only when it split or has one child (`Node::is_bare`, with no contract: if it were never true the tree would stay right but not get shallower, so the test `draining_a_deep_tree_shrinks_it` checks the root).
   - **Runs of cells are copied with one header write.** `copy_run` in `src/page.rt` writes each cell with `write_cell` and the header once at the end; `compact`, `Page::append` and, through `append`, `deal` use it. Before, each cell went in with `insert_cell`. `make_room`, shared by `insert` and `append`, moves the line once for the whole run, so an appended run no longer moves it again and again; `move_line` sets it in place if the page has no cells. In `src/leaf.rt`, `cut` finds where `deal` cuts the run before anything is copied.
   - Proofs. `specs/Page.antt` names what a header write and a cell write do (`headed`, `written`), and `with_cell` is stated with them. `copy_run`'s invariant is that the bytes would be a page if the header were written now. `add-cell` in `proofs/PageRun.antt` is the heart: writing a cell after the others and then the header is what `insert_cell` does to the page that had the header, so `with-cell` is used as it was. `proofs/PageAppend.antt` now has the lemmas on runs of cells, and `CutAt` in `specs/Leaf.antt` says where `cut` cuts.
   - Results, ns, before / now / `BTreeMap`, best of 25 interleaved runs at 100,000 keys and of 5 at 1M:

       | | 8-byte keys, 100,000 | 72-byte keys, shared prefix, 100,000 | 72-byte keys, differing first, 100,000 | 8-byte keys, 1M | 72-byte keys, shared prefix, 1M |
       |---|---|---|---|---|---|
       | insert | 173 / 165 / 286 | 344 / 340 / 455 | 280 / 274 / 313 | 324 / 320 / 555 | 713 / 717 / 992 |
       | remove | 186 / 131 / 222 | 375 / 266 / 379 | 327 / 209 / 282 | 407 / 335 / 722 | 772 / 640 / 925 |

     - So removes take 29 to 36% less time at 100,000 keys and about 17% less at 1M, and are ahead of `BTreeMap` for every kind of key timed. Inserts gain 1 to 5% at best, within the noise.
     - Gets and ranges are as before, and so is memory. `numbers::BPlusTreeMap` shares none of this code and wasn't timed again.
   - Tried and dropped: writing the header and the slots at the widths they are read at, and passing the count on instead of reading it again, both meant to avoid waiting for bytes just written. Neither helped inserts, and the first made scans 5 to 15% slower.
   - Not tried then: proving that the heads are right. 10j does it.
   - Refused mutations, 18: `copy_run` with the count or the end not raised, the depth raised late, the garbage dropped, one cell left out, the line and the end swapped; a value's offset not counted from the header; `clear` with the wrong end; `move_line` that clears a page with a cell; `make_room` with one slot too few, without the keys' depth, or that says yes when there is no room; a size without its slot; `append` with room for one cell too few; `cut` that ignores the right page, or is one byte off, or forgets the header; `deal` that leaves out a cell. Two more, which no proof can refuse, are caught by tests: a tree that never gets shallower, and an appended cell with no head.
- 10j (done). The heads are proved right, so a search relies on them. The maps' contracts are unchanged.
   - Before, a search took the heads as a guess and compared a key on each side of it. Now `Heads::window` gives the cells whose head is the searched key's own, and `confirm` reads one key, to see that the searched key shares the bytes that the heads skip. If it does, the cells before the window are below it and those after above it. Most often the window is empty or one cell, so an insert compares no key but that one, or one more.
   - `Guides` in `specs/Heads.antt` says that the heads are each key's four bytes after `skip`, and that all keys share the `skip` before. It is `guided`, a second invariant of `Page`. `around-keys` in `proofs/Heads.antt` is the heart: around the heads means around the keys. It needs every byte below 256, which Rattle gives as a fact of the type, and `skip` = 0 needs no key read.
   - The contracts don't say how many bytes are skipped: with 0 all would be right, and slow. The test `heads_skip_what_the_keys_share` looks at that.
   - Timed as unproved prototypes first. Checking one cell for the skipped bytes was as fast as keeping a copy of them beside the heads (in a `Vec`, or in one word when they are at most 8), so there is no copy.
   - What the speed depended on: `insert` compares the shared bytes as one slice and counts them only if they differ; `window` looks at the next head before it halves again for the end; `seek` compares the first cell in the window before it confirms anything, since a key that is there needs no more. Without these three the proved form was slower than the prototype. Making a head with shifts instead of sums made no difference.
   - Results, ns, before / now / `BTreeMap`, best of 20 to 25 interleaved runs at 100,000 keys and of 5 at 1M, on a machine busier than for 10i:

       | | 8-byte keys, 100,000 | 72-byte keys, shared prefix, 100,000 | 72-byte keys, differing first, 100,000 | 8-byte keys, 1M | 72-byte keys, shared prefix, 1M |
       |---|---|---|---|---|---|
       | insert | 176 / 168 / 293 | 360 / 311 / 460 | 310 / 283 / 339 | 429 / 415 / 822 | 1120 / 780 / 1313 |
       | get | 98 / 81 / 227 | 221 / 191 / 451 | 192 / 185 / 347 | 403 / 299 / 832 | 581 / 600 / 1181 |
       | remove | 136 / 134 / 231 | 280 / 229 / 398 | 243 / 238 / 299 | 444 / 374 / 719 | 703 / 667 / 1160 |

     - Inserts of long keys take 9 to 14% less time at 100,000 keys, and gets 4 to 17% less over all kinds of key. In a quieter sitting, medians fell by 7% at `insert`, 13% at `get` and 6% at `remove` for keys that differ first, and by 19, 15 and 18% for those with a shared prefix. The 1M columns are rough: the 1120 is surely a bad sitting for the old build.
     - At 1M with keys that differ first, in shuffled order, 12 runs each: insert 499 / 470, get 358 / 376, remove 464 / 468, range of 100 1054 / 1198 (first quartiles 1278 / 1348). An earlier build of the same algorithm had 479, 328, 441 and 977, so the differences there are between builds, and nothing is established.
     - Memory is as before. `numbers::BPlusTreeMap` shares none of this code and wasn't timed again.
   - Refused mutations, 27: `head` with two weights swapped, a byte off, or a short key's last byte left out; `below` with `<=`, half off by one, or its last step left out; `window` without its look at the next head, ending at `h`, or ending early at the largest head; `start` that skips too much; `insert` that keeps `skip`, keeps the old heads, or puts the head last; `shared` that compares nothing; `share` that compares half; `note` with a key as its own neighbour, a head missing, or its result ignored; `confirm` that doesn't check, checks only when nothing is skipped, or leaves out the last cell; `Page::remove` that leaves the head, `Page::insert` that adds none, `Page::append` that misses one or all; `seek` that takes the first cell in the window without comparing, or doesn't confirm.
- 10k (done). The `u64` map's faster short scans (item 8 of the fixed-size nodes, below) for the byte-string map, proved, with the maps' contracts unchanged.
   - `Path` as there: the innermost level beside the `Vec`, `step` in place, no empty level stored. `step` also says whether the child is known to be `Under` `hi`, and if it is, reads the length of the leaf after it in that branch (`fetch`), so that the processor fetches it early.
   - `onto-full`, `onto-none`, `kept-snoc`, `kept-unsnoc` and `innermost` moved from `proofs/Numbers/Cursor.antt` to `proofs/CursorK.antt`, for any order; both maps use them. The byte map's `Path` goals are in `proofs/Scan.antt`.
   - Results, scans alone (`bench N strings PAD back now WIDTH`), ns, best / median, 13 interleaved runs at 100,000 keys and 5 at 1M:

       | | before | now | `BTreeMap` |
       |---|---|---|---|
       | 100,000, 8-byte keys, 10 | 244 / 260 | 238 / 261 | 403 / 435 |
       | 100 | 539 / 582 | 536 / 576 | 872 / 985 |
       | 10,000 | 22,085 / 22,372 | 21,715 / 21,804 | 30,347 / 31,843 |
       | 100,000, 72-byte keys, 10 | 443 / 490 | 364 / 452 | 827 / 870 |
       | 100 | 875 / 914 | 849 / 879 | 1376 / 1524 |
       | 10,000 | 33,394 / 34,247 | 31,269 / 32,973 | 22,251 / 27,449 |
       | 1M, 8-byte keys, 100 | 1112 / 1147 | 1092 / 1559 | 2212 / 2292 |
       | 10,000 | 27,321 / 28,176 | 25,806 / 29,686 | 59,494 / 81,048 |
       | 1M, 72-byte keys, 100 | 2456 / 2997 | 2448 / 2474 | 3800 / 4750 |
       | 10,000 | 66,463 / 94,860 | 58,926 / 60,269 | 75,888 / 93,303 |

     - So the gains are far smaller than the `u64` map's: 8 to 18% in best and median for 10 long keys, 4 to 11% for 10,000 long keys, 5% for 10 short keys at 10,000 keys, and mostly within the noise otherwise. The 1M rows are rough. Other operations are as before.
   - Tried and dropped, each timed unproved:
     - Reading more of the next leaf than its length (its first value, or its last key): long scans 20 to 45% slower.
     - Fetching before the level is put back, in place of after: scans of 10 lose what `Path` gains.
     - Leaving out levels past `hi` in `range`, as the `u64` map does: 2 to 4% faster with 8-byte keys, 5 to 6% slower for 100 entries of 72-byte keys, and `Seps::reached` would have to promise more.
   - So `range` still allocates the stack's 96-byte block when the tree has three levels: at 100,000 keys, 78% of ranges with 8-byte keys and nearly all with 72-byte ones. With two levels the one level is beside the stack, and it doesn't.
   - Refused mutations, 9: `push` that keeps an empty level or loses one with one child; `step` that pops with a child left, keeps the child it gives, gives the wrong one, says `whole` without asking, or asks the wrong separator; `clear` that leaves either part.
- 10l (done). Long ranges over long keys again, proved, with the maps' contracts unchanged.
   - Where the time went: in the processor, not in memory. With everything in cache (2000 keys of 72 bytes, sums of 1900) an entry took 2.4 ns against `BTreeMap`'s 0.86. `next` was one large function that wasn't inlined, so each entry cost a call, its result written to memory, and a key slice worked out for a caller that ignores it. There were no bounds checks: the proofs already remove those.
   - `next` is now only the step within a leaf, `#[inline(always)]`, and `onward`, `#[inline(never)]`, is what `next` was, with the same contract. That alone took 10,000 long keys from 35,383 to 21,521 and 10,000 short ones from 22,072 to 9612.
   - The cursor holds `Cells`, a page's bytes lent as a slice, with `WellFormed` as its invariant, in place of the leaf, so an entry takes one jump less: another 5 to 10%. `rd_at`, `low_at`, `high_at`, `key_at` and `value_at` read a slice; `rd`, `low`, `high`, `key_in` and `value_in` call them with the page's `Vec`. (Giving those five a slice directly put a `deref` in every writer's proof.)
   - Proofs: in `proofs/Scan.antt` the answers for `next` became those for `onward`, and `gives` is the step that both use.
   - Results, scans alone, ns, best / median, 13 interleaved runs at 100,000 keys, 8 and 6 at 1M, on a noisy machine:

       | | before | now | `BTreeMap` |
       |---|---|---|---|
       | 100,000, 72-byte keys, 10 | 520 / 754 | 464 / 606 | 1004 / 1150 |
       | 100 | 870 / 1308 | 918 / 1013 | 1571 / 2189 |
       | 10,000 | 30,903 / 35,482 | 20,225 / 27,714 | 23,715 / 30,317 |
       | 10,000, differing first | 28,165 / 32,876 | 17,789 / 24,641 | 24,539 / 34,464 |
       | 100,000, 8-byte keys, 10 | 276 / 338 | 246 / 308 | 510 / 613 |
       | 100 | 600 / 645 | 452 / 525 | 1039 / 1383 |
       | 10,000 | 22,077 / 25,863 | 8984 / 13,823 | 31,696 / 38,297 |
       | 1M, 72-byte keys, 10,000 | 74,746 / 101,438 | 74,402 / 85,485 | 74,875 / 99,349 |
       | 1M, 8-byte keys, 10,000 | 38,929 / 45,307 | 17,872 / 19,030 | 90,599 / 121,698 |
       | keys read too, 100,000, 72-byte, 10,000 | 47,865 / 54,573 | 39,511 / 40,644 | 59,862 / 66,391 |
       | keys read too, 100,000, 8-byte, 10,000 | 24,563 / 40,690 | 15,072 / 15,639 | 45,892 / 54,970 |

     - At 1M, long ranges of long keys wait for memory, so nothing is gained there. Other operations are as before.
   - Tried and dropped: reading the length of the leaf after next, too or instead (no gain), and the next leaf's first value (up to 15% slower).
   - The same split of the `u64` map's `next` was tried later, unproved, and dropped: sums of 100 were 22 to 30% slower, and sums of 10,000 nearly twice as slow.
   - Refused mutations, 8: `next` that goes past the cut, skips an entry, repeats one, or stops at the leaf's end; `onward` that keeps the old leaf; `Cells` with key and value swapped or one cell on; `high_at` a byte off.
- 10m (done). Long ranges over very long keys, proved, with the maps' contracts unchanged.
   - Where the time went: at 508-byte keys that differ last, separators are as long as keys, a branch has about five children, and the cursor compared a separator with `hi` for every leaf (46% of the time), and read the last key of each branch's last leaf.
   - Once a branch is known to be under `hi`, so is all that's below it. The cursor keeps `sure`, how many of its levels, the innermost ones, have only such keys (`specs.Sure`), and `step` compares nothing while there are any. The path, its levels and their model are as before.
   - Proofs: `sure-none`, `sure-snoc`, `sure-unsnoc` and `sure-onto` in `proofs/Scan.antt`. A count over 64 goes back to 0, which is always true, so there's no overflow to rule out.
   - Results, scans alone, ns, best / median, 5 interleaved runs at 100,000 keys, 7 for the shorter keys, 3 at 1M:

       | | before | now | `BTreeMap` |
       |---|---|---|---|
       | 508-byte keys, 10,000 | 195,964 / 219,289 | 70,140 / 70,413 | 27,823 / 30,886 |
       | 100 | 4141 / 5108 | 3654 / 4138 | 3831 / 3938 |
       | differing first, 10,000 | 47,104 / 48,755 | 40,955 / 42,503 | 24,714 / 28,315 |
       | 208-byte keys, 10,000 | 53,932 / 55,147 | 28,153 / 28,496 | 28,220 / 28,969 |
       | 100 | 1622 / 1677 | 1663 / 1684 | 2350 / 2383 |
       | 72-byte keys, 10,000 | 20,043 / 20,340 | 16,806 / 17,464 | |
       | 1M, 72-byte keys, 10,000 | 58,801 / 82,180 | 51,496 / 54,634 | |

     - Shorter ranges, and 8-byte keys, are as before.
   - Other ways, timed unproved: a flag in each level (as fast, but a level's model would have to change), and one flag for the innermost level only (118,000 where the count takes 73,000, at 508 bytes).
   - What is left at 508 bytes is mostly the number of pages: five or six entries to a page. Not tried: keeping the start that a page's keys share only once.
   - Refused mutations, 7: `step` that always says `whole`, keeps a level counted that is used up, or counts one it doesn't know; `onward` that counts two for one, counts without knowing, or counts an empty level; `range` that starts with one counted. Three of them ("always", "without knowing", "empty level") failed because the proof names a part of the code that was gone, which doesn't show that the claim was false.

### Shared starts, prototyped

A page keeps the start that its keys share once (its stem), and only the rest of each key. Unproved, not in the library: `bench/shared-starts.patch` has the second version, below, and building it needs `proved = False` in `BUILD.bazel`. Kent said "prototype shared starts".

- Two forms: in branches only, and in leaves too.
  - Branches never lend a separator, so that form changes no public contract.
  - **Leaves lend whole keys through `range`, as one slice each. With stems a leaf has no such slice, so the item type and the contract of `range` would have to change**, for instance to lend a key in two parts. In the prototype `range` lends only the rest of the key, which is wrong; the benchmark doesn't look at it.
- ns, best of 3 or 4 interleaved runs at 100,000 keys; the scans by themselves. Keys are a long start and then 8 bytes that differ. "Groups": each 100 keys in a row have a start of their own (PAD + 1000 in the patched benchmark).

  | | get: now | branches | leaves too | `BTreeMap` | scan of 10,000: now | branches | leaves too | `BTreeMap` |
  |---|---|---|---|---|---|---|---|---|
  | 508 bytes, one start | 711 | 460 | 208 | 1164 | 67,183 | 48,736 | 8692 | 27,823 |
  | 508, groups | 934 | 693 | 406 | 1051 | 64,607 | 55,333 | 16,005 | 27,143 |
  | 208, one start | 329 | 281 | 174 | 710 | 26,922 | 35,540 | 10,228 | 28,220 |
  | 208, groups | 530 | 423 | 277 | 672 | 26,306 | 25,949 | 14,522 | 27,208 |
  | 72, one start | 165 | 158 | 124 | 424 | 16,807 | 19,544 | 9308 | |
  | 72, groups | 245 | 211 | 229 | 396 | 16,680 | 16,907 | 14,461 | 25,996 |
  | 8 | 77 | 79 | 79 | 207 | | | | |

  (`BTreeMap`'s long scans of one start are from 10m's runs.)

- Memory of the whole process, 508-byte keys: 98 MB now, 83 with branches, 12 with leaves too, 60 for `BTreeMap`. In groups: 98, 94, 14, 60.
- Insert and remove gain with one start (508 bytes, leaves too: 1261 to 308, 1019 to 281) and lose badly in groups (1448 to 7871, 1086 to 8790). With 8-byte keys, insert goes from 153 to 212 with leaves too.
- Why groups lose: a key that doesn't share a page's start makes all its keys grow, and they may fill many pages. Such a key is always the first or last, so the page can be split there, but that leaves a light node, which each later change below the same branch tries to merge again. The prototype also copies every cell for each try, and looks for the split point one by one, so how much is the idea's and how much its own isn't known.
- What a proof would need: a model that puts the stem before each key; and, for groups, either light nodes at such borders (`Full` would be weaker) or cells that say how much of the stem they share, so that a page never grows. The second isn't tried.
- Checked only by the benchmark: every key is found and removed, and the scans' sums agree with `BTreeMap`'s, but all values are the same. Not timed: a caller that reads the keys.

- **Second version.** Kent said yes to `range` lending each key in two parts, the shared start and the rest. Leaves and branches both use it (`src/packed.rt` in the patch).
  - Keys ascend, so the ones that share a page's start are next to each other. The page keeps the start and where that run begins and ends. Keys outside the run stay whole. So the start never has to get shorter, and a page never grows.
  - A node is light by what its cells would weigh with whole keys, which is what `weight` means now. So the rule for merging, and `Full`, should stay as they are.
  - A full page looks for the start that saves most, out of a few likely ones. If the page is then at most 3400 bytes it stays one page, and otherwise it splits at half of what the cells take. Keys under 16 bytes never have a start.
  - Checked against `BTreeMap` on 1,000,000 random operations over ten seeds, whole keys and values compared (`bench STEPS check SEED`): keys of up to 900 bytes made of a few repeated runs, and growing and shrinking by turns.
  - ns, best of 3 runs (508 and 208 bytes) or 5, at 100,000 keys, now / second version / `BTreeMap`:

    | | insert | get | range of 100 | remove |
    |---|---|---|---|---|
    | 508 bytes, one start | 1191 / 404 / 1296 | 702 / 204 / 1098 | 3666 / 670 / 3065 | 939 / 247 / 1063 |
    | 508, groups | 1296 / 874 / 1070 | 825 / 389 / 975 | 3747 / 1222 / 2324 | 1126 / 494 / 868 |
    | 208, groups | 667 / 658 / 675 | 512 / 291 / 597 | 1549 / 1093 / 1561 | 569 / 390 / 596 |
    | 72, one start | 272 / 203 / 414 | 167 / 104 / 410 | 577 / 439 / 1230 | 211 / 154 / 369 |
    | 72, groups | 340 / 401 / 383 | 219 / 172 / 396 | 622 / 705 / 1129 | 258 / 254 / 382 |
    | 72, differing first | 224 / 221 / 290 | 127 / 130 / 305 | 494 / 463 / 970 | 185 / 197 / 286 |
    | 8 | 151 / 151 / 256 | 76 / 76 / 209 | 251 / 267 / 713 | 128 / 147 / 210 |

  - Scans of 10,000 by themselves, best of 3, values only and then with each key copied out (WIDTH + 1,000,000):

    | | values only | keys copied |
    |---|---|---|
    | 508, one start | | 286,684 / 60,390 / 262,039 |
    | 508, groups | 62,972 / 18,373 / 22,772 | 297,211 / 79,113 / 267,721 |
    | 72, one start | 16,703 / 7345 / 21,314 | 47,506 / 33,493 / 82,306 |
    | 8 | 8540 / 8879 / 26,264 | 22,864 / 30,018 / 44,852 |

  - Memory of the whole process, 200,000 keys, MB: 508 one start 197 / 12 or less / 117; 508 groups 197 / 33 / 117; 72 one start 29 / 12 or less / 43; 72 groups 29 / 17 / 43. (12 is the least that this way of measuring shows.)
  - What it costs: 8-byte keys lose 15% at remove, 4 to 11% at scans, and 31% at scans that copy keys; 72-byte keys in groups lose 18% at insert and 13% at ranges of 100.
  - Not tried: 1M keys; long values.

### Fixed-size nodes, prototyped

Kent didn't ask for byte strings of any length, and asked about fixed-size keys and values, a fixed number to a node, sized for the L1 and L2 caches. Tried as an unproved prototype, `bench/src/fixed.rt`, timed by `bench/src/lines.rt` (`bench N fixed [LEAF BRANCH [count|halve|both]]`; `bench 0 fixed LEAF BRANCH` checks against `BTreeMap` on 400,000 random operations, which every size passes).

- A node is one flat block of 64 bytes to 4 KiB: 8-byte keys, then 8-byte values (a leaf) or 4-byte child numbers (a branch). Nodes are in two `Vec`s, named by index, leaves linked to the next one. Nothing else is in a node.
- Unused key places hold the largest number, so a search always looks at the whole row and takes the same steps. Searching only the keys in use, whose number the processor can't predict, was up to twice as slow at `get`.
- Leaves of 2 KiB (127 entries) under branches of 512 bytes (42 separators), searched by counting the keys below, were best over all. Leaves of 64 and 128 bytes, one or two cache lines, were worst at everything: more levels, and a miss for each. Counting beats halving when each lookup depends on the last; halving beats counting at independent lookups, mostly.
- Rattle's `BTreeMap` is itself built like this: 15 to 63 entries to a node in flat rows, and a search for small numbers that doesn't branch. It is a strong opponent, not a plain one.
- Medians of 9 interleaved runs, 1M random `u64` keys and values, ns. The machine is noisy: the best run is often 1.5 times faster than the median, so differences under about 1.5 times aren't established.

  | | insert | get | get, each depending on the last | sum of 100 | sum of 10,000 | remove |
  |---|---|---|---|---|---|---|
  | byte pages (now) | 622 | 685 | 755 | 2184 | 136,730 | 943 |
  | proved `u64` tree (`b1f1b78`) | 300 | 381 | 474 | 969 | 46,076 | 366 |
  | `BTreeMap<u64, u64>` | 234 | 235 | 629 | 1033 | 30,436 | 262 |
  | fixed, 2 KiB / 512 | 218 | 177 | 240 | 387 | 11,273 | 220 |

  At 100,000 keys (8 runs), `BTreeMap` leads at insert (72 / 108), get (40 / 67) and remove (76 / 99), and the fixed nodes at sums (196 / 154, 7564 / 3616).
- 23 bytes per entry in nodes, not counting the room a growing `Vec` keeps spare.
- Not tried: more than 1M keys and other widths of key and value.
- The sums above went a leaf at a time for the fixed nodes, and an entry at a time for the others. With a cursor for every map, as below, the fixed nodes keep their lead.
- **Boxed nodes, as the proofs have them** (`bench/src/boxed.rt`, `bench N boxed [KIND]`): each branch owns its children, leaves aren't linked, and a cursor keeps its way down as a stack. Same leaves of 127 entries and branches of 42 separators. Medians of 8 interleaved runs at 1M keys, ns:

  | | insert | get | chained get | sum of 100 | sum of 10,000 | remove |
  |---|---|---|---|---|---|---|
  | byte pages | 699 | 767 | 621 | 1469 | 88,564 | 696 |
  | `BTreeMap<u64, u64>` | 206 | 169 | 463 | 754 | 21,944 | 227 |
  | proved `u64` tree (`b1f1b78`) | 210 | 154 | 318 | 545 | 21,647 | 199 |
  | fixed, by index | 185 | 162 | 197 | 326 | 9573 | 192 |
  | fixed, boxed, children in a `Vec` | 196 | 136 | 174 | 376 | 16,514 | 175 |
  | fixed, boxed, children in the branch | 176 | 159 | 216 | 456 | 18,853 | 184 |

  - Owning the children costs nothing at point operations, and about 1.7 times at long scans, which lose the links. Children in a `Vec` or in the branch: no difference. So nodes by index aren't worth a new kind of proof.
  - Over the old proved `u64` tree the gain is clear only at chained gets (1.8 times) and perhaps sums of 100 (1.4 times); the rest is within the noise. That run of it was quieter than the one in the table above.
  - Leaves of 31 entries were slower at everything, and branches of 84 separators no faster. All three kinds of fixed node take 23 bytes per entry.
- Kent asked for both versions: a map with fixed-size nodes beside the one for byte strings. In two steps:
  1. (done) The proved `u64` tree of `b1f1b78` is back as `bplustree::numbers::BPlusTreeMap<V>`, code unchanged but for names, with its 20 tests. Its proofs carried over once the lemmas cut since then were back. Refused mutations: `split` at a quarter, `route`, `count_below` and `search` off by one at an equal key, `rebalance` picking the wrong neighbour, `range` starting at the last child or lending `hi`, and counting replacements. It runs as fast as it did (medians of 7 interleaved runs at 1M keys, ns, back / old build): insert 148 / 167, get 121 / 130, chained get 254 / 233, sum of 100 478 / 428, sum of 10,000 19,414 / 17,777, remove 153 / 164.
  2. (stopped: sizes gave the gain, flat rows didn't. Kent decided to leave the nodes as they are.) Before proving flat nodes, `bench N flat` timed each part of them alone. `sizes-L-B` (`bench/src/plain.rt`) is the proved code without contracts and with other limits; `keys` (`bench/src/kept.rt`) has flat rows of keys and separators and a `Vec` of values, so values of any type; `all` is the boxed fixed node, with `u64` values only. Medians, each map in its own process, ns:

     | 1M keys, 13 runs | insert | get | chained get | sum of 100 | sum of 10,000 | remove |
     |---|---|---|---|---|---|---|
     | 64 entries, 64 children (before) | 167 | 152 | 314 | 584 | 24,007 | 181 |
     | proved map, 127 and 64 (now) | 162 | 119 | 175 | 331 | 14,088 | 147 |
     | `all`: flat nodes | 165 | 124 | 174 | 365 | 13,106 | 162 |
     | `BTreeMap<u64, u64>` | 136 | 115 | 272 | 538 | 17,808 | 156 |

     | 100,000 keys, 15 runs | insert | get | chained get | sum of 100 | sum of 10,000 | remove |
     |---|---|---|---|---|---|---|
     | before | 94 | 60 | 80 | 192 | 10,274 | 109 |
     | now | 100 | 62 | 78 | 170 | 8294 | 87 |
     | `all` | 91 | 55 | 74 | 185 | 6678 | 82 |
     | `BTreeMap<u64, u64>` | 71 | 31 | 70 | 162 | 6253 | 61 |

     - So the proved map now has leaves of 127 entries, still with values of any type. It took one new constant and two renamed goals. Flat rows would add about 10% at some operations at 100,000 keys, 20% at sums of 10,000, and nothing clear at 1M.
     - `keys` was slower at 1M than either: its leaf is a box with a `Vec` in it, so a value is one more jump away. Leaves of 255 entries, or branches of 43 or 127 children, were no better than 127 and 64.
     - When a leaf merges was tried both ways, both proved. Merging under 32 entries removes 15 to 25% faster than merging under 64 (half full; a child then weighs 2 and an entry 1). Merging under 64 scans about 10% faster after 7 of every 8 entries have gone (`bench N thin`). Kept: 32.
     - Time each map in its own process: one timed after the byte pages in the same process came out up to twice as slow.
  3. (done) Kent asked for this map to be more competitive. The gap to `BTreeMap` was at 100,000 keys and fewer. Sampling with `perf` put 60% of an insert in the leaf and 29% in the branches; a `get` was nearly all search. Tried in `bench/src/plain.rt` (`bench N flat search-W`), ns, best runs:
     - **Kept: `get` probes in a map under `PROBED` (200,000) entries, and counts above.** `probe` takes three or four rounds of three probes that don't wait for each other. Committed map before / after / `BTreeMap`: 41 / 17 / 14 at 10,000 keys, 62 / 41 / 30 at 100,000; level from 250,000 up. Probing at 1M is slower (170 / 128), as counting reads the keys in order and so the next ones are fetched ahead. Where each key depends on the last answer, probing is up to 5% slower at 100,000 and about 30% at 250,000, so the switch is at 200,000 and not at 300,000, though separate gets would gain up to there.
     - Its proof has no loop: `atmost_count` stays between two bounds, and each round leaves a quarter of the distance (`proofs/Numbers/Probe.antt`). `SMALL` is a const parameter: as a run-time flag it slowed counting by 10 to 15%. Refused mutations: the first round too short, a clamp off by one, a strict probe, the last probe left out, `key` for `key - 1` in a leaf, and rows wider than the four rounds reach.
     - No gain at insert or remove from: any search there, no `rebalance` after an insert, not moving the root at each remove, leaves of 64 or 96. No gain at scans from: a leaf's end found once instead of comparing each key, or the change of leaf in a function of its own.
     - `padded` (`bench/src/padded.rt`): rows of fixed length holding the largest number where unused, each in its own box. With 63 entries and halving, get 28 at 100,000 keys; insert 86 to 92, against 98 for the proved map and 70 for `BTreeMap`. So that change of layout alone doesn't close the gap at insert and remove.
  4. (done: one pass, then nodes in one block) Insert and remove at 100,000 keys. Kent said go to a prototype of nodes in one block (`bench/src/block.rt`: length, keys, and values or children as `Slot`s, so values of any type). The block turned out not to be what `BTreeMap` gains by. Two other things are, and both work with rows in `Vec`s (`once-L-W` in `bench/src/plain.rt`):
     - One pass: `insert` and `remove` go down in a loop and are done, unless the leaf has to split or merge; only then do they start again as now. `once-127-31`.
     - Shifts whose number of steps doesn't depend on the place, so that the processor has nothing to guess wrong (`bench/src/shift.rt`, raw), in leaves of 63 entries: `once-63-51b`. In leaves of 127 that gains little.

     Best of 9 runs at 100,000 keys, then of 4 at 1M, ns; `now` is the proved map. `once-127-31` at 100,000 is from an earlier 15 runs, when `now` was 97 / 38 / 79 / 8072 / 88:

     | | insert | get | chained get | sum of 10,000 | remove |
     |---|---|---|---|---|---|
     | now | 98, 163 | 39, 115 | 80, 155 | 7950, 11,837 | 87, 158 |
     | one pass, 127 | 82, 150 | 37, 105 | 78, 160 | 7911, 12,300 | 82, 137 |
     | one pass, steady shifts, 63 | 65, 126 | 33, 105 | 74, 205 | 9408, 21,779 | 65, 133 |
     | one block, steady, 63, counting | 73, 134 | 42, 100 | 72, 162 | 7779, 14,874 | 60, 158 |
     | one block, steady, 63, halving | 61, - | 25, - | 80, - | 8095, - | 57, - |
     | one block, 127, counting | 88, 156 | 57, 120 | 75, 148 | 6102, 11,116 | 81, 159 |
     | `BTreeMap` | 67, 127 | 29, 101 | 66, 218 | 8058, 16,521 | 57, 133 |

     - **Kept: one pass** (Kent said go). `Node::quick_insert` and `quick_remove` call themselves on one child as their last act, which the compiler turns into a loop; each branch's proof is then "one child replaced" (`proofs/Numbers/Quick.antt`). A full leaf, or one with 32 entries or fewer, answers `Err` with nothing changed, and the map falls back to `insert_splitting` or `remove_merging`, the code from before. `Stout` says why no branch above needs `rebalance`: the child has at least 32, or no fewer than it had. Contracts of the map are unchanged. Best of 15 runs at 100,000 and 13 at 1M, before / after / `BTreeMap`: insert 100 / 86 / 69 and 161 / 153 / 129; remove 91 / 82 / 58 and 154 / 137 / 130; gets and scans level.
     - Refused mutations: one entry too many in a full leaf (accepted until `quick_insert` got its clause `room`; the splitting code still doesn't state that a leaf holds at most 127), a removal from a leaf of 32, counts the wrong way round, the wrong child, and a refused removal reported as a miss.
     - So one pass needs no change of layout. Leaves of 63 reach `BTreeMap` at insert, but at 1M they lose the lead at long scans.
     - Sums of 100 in the `once` kinds are about 35% too slow, from the range code that those kinds carry and not from their nodes: don't judge by them.
     - **Kept: nodes in one block, up to 63 entries or children, steady shifts, halving search** (Kent said "prove single-block nodes"). Any value type and all public contracts as before. Old proved map / new / `BTreeMap`, best and median ns, 13 interleaved runs at 100,000 keys and 7 at 1M:

       | | insert | get | chained get | sum of 100 | sum of 10,000 | remove |
       |---|---|---|---|---|---|---|
       | 100,000: before | 83, 87 | 38, 40 | 79, 82 | 166, 170 | 8091, 8295 | 79, 81 |
       | now | 65, 67 | 25, 27 | 69, 71 | 168, 178 | 8555, 9024 | 64, 66 |
       | `BTreeMap` | 65, 68 | 28, 30 | 64, 67 | 158, 165 | 8203, 8381 | 55, 58 |
       | 1M: before | 154, 157 | 115, 119 | 162, 172 | 301, 317 | 12,059, 13,510 | 140, 149 |
       | now | 130, 139 | 89, 97 | 240, 254 | 448, 496 | 17,565, 18,927 | 156, 159 |
       | `BTreeMap` | 130, 168 | 104, 111 | 228, 238 | 442, 615 | 16,077, 19,568 | 131, 150 |

     - So it gains 20 to 30% at insert, get and remove at 100,000 keys, and gives up the lead at chained gets and scans at 1M, where the old leaves of 127 were 1.5 times faster. Remove is still 14% behind `BTreeMap` at 100,000.
     - `PROBED` and counting are gone: one search serves every size.
     - Reborrow a box once (`let other = &mut *more;`) before changing two of its fields: otherwise the node's invariant is checked between the two changes, when it doesn't hold.
     - Refused mutations, 16: a shift or a deal that forgets items, a slot not padded after a removal or a deal, no case for the largest key, a strict probe, lengths swapped, a leaf split at a quarter, one that keeps 64, values dealt unlike keys, the wrong separator out of a branch, and quick changes to a leaf that is full or has 16. Accepted, 1: a row that forgets to drop its last item. Contracts don't speak of drops; the test `each_value_is_dropped_once` catches it.
  5. (done) Remove at 100,000 keys, which was 9 ns behind `BTreeMap` (Kent said "speed up remove").
     - It wasn't the shifting. `remove` was behind by about as much as a chained `get`, at 10,000 keys and at 100,000: it waits for the search in each node, which had four steps that each waited for the last.
     - **Kept: `probe` in two rounds**, seven probes at the ends of the eights and then all of one eight. More probes, but fewer steps in a row. Before / now / `BTreeMap`, best and median ns of 31 interleaved runs, 7 at 1M:

       | | insert | get | chained get | sum of 100 | sum of 10,000 | remove |
       |---|---|---|---|---|---|---|
       | 10,000: before | 48, 56 | 14, 15 | 43, 45 | 124, 127 | 6427, 6587 | 43, 47 |
       | now | 44, 52 | 18, 20 | 37, 41 | 116, 122 | 6413, 6566 | 40, 43 |
       | `BTreeMap` | 46, 54 | 14, 16 | 38, 41 | 132, 139 | 7714, 7946 | 38, 40 |
       | 100,000: before | 66, 72 | 26, 28 | 70, 76 | 167, 181 | 8415, 8982 | 64, 70 |
       | now | 60, 65 | 31, 34 | 61, 67 | 156, 195 | 8413, 10,394 | 57, 62 |
       | `BTreeMap` | 67, 70 | 29, 31 | 64, 70 | 156, 185 | 8188, 8527 | 57, 62 |
       | 1M: before | 141, 175 | 104, 127 | 296, 336 | 568, 773 | 18,512, 27,613 | 158, 203 |
       | now | 131, 150 | 101, 142 | 201, 295 | 411, 645 | 17,193, 27,395 | 131, 185 |
       | `BTreeMap` | 142, 151 | 119, 140 | 231, 277 | 503, 666 | 17,412, 26,049 | 138, 153 |

     - The price is a `get` that nothing waits for: 4 to 5 ns slower, as the processor overlaps such gets and then only the number of probes counts.
     - No gain at remove from: taking the value before the key, shifting half a row when the rest is empty, `move_within` for every shift (worse at 10,000), merging under 8, rows that begin a cache line, or the count without a branch. Counting all 64 keys, or three probes and then 16 keys, was slower than two rounds of eight.
     - Its proof is one invariant a round: either every key probed so far is at most `key`, or the place was found. A round with a symbolic step would have to know that the step divides the distance, so the two rounds are written out.
     - `bench 0 flat` didn't check the proved map itself, only the prototypes (`bench 0 fixed 0` did). It does now, and it agrees with `BTreeMap`.
     - Refused mutations: each round one probe short, the wrong key of an eight, and `<` for `<=` in each round.
  6. (done) Long scans (Kent said "speed up long scans").
     - **Kept: a leaf is cut at `hi` once**, by `Keys::until`, as the cursor enters it, and `next` compares no keys. Usually the last key is below `hi`, and that is the only key read, so a scan that wants only values leaves the row of keys alone.
     - **Kept: `fetch_second`** reads the two lengths of the next leaf as the cursor enters one, so that the processor fetches it early. `black_box` keeps the compiler from dropping the reads. It proves nothing and needs no proof: only speed depends on it.
     - The cut alone took sums of 10,000 at 100,000 keys from 8481 to 7066 ns, the early read alone to 7654, and both to 6015; best of 15.
     - Before / now / `BTreeMap`, best and median ns (31, 21 and 14 interleaved runs), and the map of `53cca55` with leaves of 127:

       | | sum of 100 | sum of 10,000 |
       |---|---|---|
       | 10,000: before | 117, 124 | 6411, 6597 |
       | now | 125, 137 | 4818, 5233 |
       | `BTreeMap` | 135, 142 | 7816, 8063 |
       | 100,000: before | 159, 239 | 8866, 11,786 |
       | now | 165, 224 | 5882, 9116 |
       | `BTreeMap` | 172, 297 | 8355, 14,613 |
       | leaves of 127 | 173, 237 | 8232, 11,286 |
       | 1M: before | 610, 754 | 23,469, 29,043 |
       | now | 577, 749 | 16,805, 22,703 |
       | `BTreeMap` | 837, 1014 | 35,365, 40,611 |
       | leaves of 127 | 466, 557 | 18,739, 23,532 |

     - So long scans at 1M are back level with the old leaves of 127. Short ones aren't, and cost 4 to 7% more than before at the smaller sizes: they pay for the cuts and gain little.
     - No gain from: reading two or three leaves ahead, or changing the top of the stack in place.
     - Proofs: `proofs/Numbers/Cut.antt`. `cut` says that what is left in range stays the same, and that nothing after a leaf that was cut is in range. `Range` has a new invariant, `below`.
     - Refused mutations, 8: a last key equal to `hi`, the last key but one, a cut after `hi`, going on past a cut leaf (in `next` and in `range`), stopping after a whole one, skipping a leaf's first entry, and not cutting.
  7. (done) Gets that nothing waits for (Kent said "speed up u64 gets").
     - **Kept: `get` has its own search**, `route_lookup` in a branch and `place_lookup` in a leaf: three rounds of three probes, each leaving a quarter (`quarter`). `insert`, `remove` and `range` keep `probe`, as they wait for the place.
     - The three rounds of before item 5 needed a fourth step, since each probe was at the first key of a quarter. Probing the last key of each quarter leaves exactly 4 x 4 x 4 places. But a full row has 65, so the last round of a leaf has a fourth probe (`one_of_four`), beside the others and not after them. A branch has room to spare (`room`), so there it isn't needed.
     - Before / now / `BTreeMap`, best and median ns of 41 interleaved runs, 21 at 1M:

       | | insert | get | chained get | sum of 100 | sum of 10,000 | remove |
       |---|---|---|---|---|---|---|
       | 10,000: before | 44, 48 | 18, 18 | 37, 39 | 120, 124 | 5827, 5904 | 40, 42 |
       | now | 44, 48 | 13, 13 | 38, 40 | 121, 127 | 4916, 5295 | 39, 42 |
       | `BTreeMap` | 46, 51 | 14, 14 | 38, 39 | 134, 140 | 7719, 7801 | 38, 38 |
       | 100,000: before | 62, 64 | 30, 33 | 61, 64 | 160, 177 | 6434, 6803 | 58, 60 |
       | now | 59, 64 | 23, 25 | 62, 66 | 182, 203 | 5828, 6224 | 58, 60 |
       | `BTreeMap` | 65, 70 | 29, 31 | 65, 68 | 163, 172 | 8117, 8385 | 57, 59 |
       | 1M: before | 119, 125 | 73, 86 | 165, 186 | 382, 405 | 11,322, 12,876 | 121, 127 |
       | now | 120, 125 | 65, 74 | 192, 201 | 409, 455 | 10,294, 13,003 | 121, 128 |
       | `BTreeMap` | 129, 133 | 89, 102 | 212, 227 | 431, 473 | 15,153, 17,737 | 130, 138 |

     - The price is a chained `get`: 1 to 2 ns more at 10,000 and 100,000 keys, and 8% more by median at 1M (16% by best run). It stays ahead of or level with `BTreeMap`.
     - The code of `range` and of the sums is the same, byte for byte, so their columns say how much a run depends on what came before it and on where code lands. By themselves (`bench 100000 again now scan`, 5 runs) sums of 100 take 176 to 180 before, 177 to 191 now, and 160 in `BTreeMap`, so there this map trails, as it did.
     - Tried and dropped: halving in six steps (get 21, but insert, remove and chained gets 5 to 14 slower); three rounds everywhere (insert and remove about 2 slower); a leaner search in the leaf alone (26); seven probes and then halving (22, chained gets 5 slower); comparing with `<` instead of looking for `key - 1` (no gain); `probe` written with one sum (no gain once it covers a full row).
     - The sitting that said 187 against 164 at 1M was a bad one: in quiet ones the old search led there too.
     - Refused mutations, 12: a first round of eights, a round left out, no fourth key in a leaf, `key` for `key - 1`, no case for the largest key, `<` for `<=` in each function, a probe one late, a wrong answer from each function, and the two searches swapped.
  8. (done) Short scans (Kent said "speed up short scans").
     - **Kept: `Path`**, the levels a cursor has left, as a type of its own whose contract is a plain stack. It holds its innermost level beside the `Vec` (`near` and `far`), so a scan that stays in one branch uses no stack. `step` takes the next child in place, and `push` leaves out a level without children (`onto`). That no stored level is empty is the type's invariant (`Kept`), so `step` needs no loop.
     - **Kept: `range` drops what is past `hi` on the way down.** If the separator after the child is at least `hi`, that level and all above it are out of range (`past-level`), and the path is cleared.
     - **Kept: `fetch_second` only if the scan gets there**, by the separator; and `range` does it too, for the leaf after the first.
     - Sums of 100 by themselves (`bench N again now scan`), best and median ns of 13 runs, before / now / `BTreeMap`: 112, 112 / 94, 95 / 111, 112 at 10,000 keys, 172, 177 / 137, 142 / 153, 157 at 100,000. At 1M the machine was busy: 400, 515 / 295, 342 / 392, 639 in one sitting, and level in another.
     - All phases, best and median ns of 41 interleaved runs, and at 1M the best of 55 in three sittings, whose medians were too noisy to use:

       | | insert | get | chained get | sum of 100 | sum of 10,000 | remove |
       |---|---|---|---|---|---|---|
       | 10,000: before | 44, 50 | 13, 13 | 38, 39 | 123, 127 | 4863, 5174 | 40, 42 |
       | now | 45, 50 | 13, 13 | 38, 40 | 122, 129 | 4378, 4577 | 40, 42 |
       | `BTreeMap` | 46, 51 | 14, 15 | 38, 40 | 132, 137 | 7842, 7888 | 38, 39 |
       | 100,000: before | 61, 67 | 23, 28 | 64, 69 | 182, 233 | 5890, 6357 | 58, 62 |
       | now | 62, 67 | 23, 26 | 63, 71 | 150, 199 | 4636, 4937 | 59, 63 |
       | `BTreeMap` | 68, 71 | 28, 32 | 65, 73 | 159, 186 | 8201, 8976 | 58, 63 |
       | 1M: before | 132 | 96 | 307 | 586 | 14,519 | 144 |
       | now | 127 | 101 | 299 | 434 | 10,475 | 153 |
       | `BTreeMap` | 143 | 121 | 326 | 556 | 19,342 | 160 |

     - `get`, `insert` and `remove` didn't change, so their columns say how much is noise.
     - Shape matters: the same `Path` with `pop` and then `push` took 187 at 100,000 keys, more than before, as the level went through an empty one and the running sum was pushed out of its register. Allocation was never the cost (1% of samples).
     - Tried and dropped: only dropping levels past `hi` (no gain at 100,000); no early fetch (slower there); skipping the look at a leaf's last key when the separator says it is whole (no gain); the lookups' three-round search for `lo`, for `hi`, or both (each slower).
     - Refused mutations, 10: a level dropped too soon (three ways), `clear` forgetting either part, `push` keeping an empty level or losing a last child, `step` taking the wrong child, keeping the child, or going up with a child left.
     - The byte-string map's cursor has a `Path` too since 10k.

### Risks

- Rebalancing (step 7) is most of the proof work.
- Very large functions can exceed AnTT's step limit: keep functions small.
- A full check took about 6 minutes on 4 cores when all proofs were in one file, and takes well under one now that they are split; check one function with `-- --only NAME`.
