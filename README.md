# BPlusTreeRattle

A B+ tree map written in [Rattle](https://github.com/anthropics/rattle), with contracts that the compiler proves. It follows the earlier BPlusTree experiments (Go, Rust, Lean), and aims to stand in for Rattle's own `std::collections::BTreeMap`.

## Status

There are two maps, both proved with no axioms:

- `bplustree::BPlusTreeMap`, from byte strings to byte strings, whose nodes are pages of bytes.
- `bplustree::numbers::BPlusTreeMap<V>`, from `u64` keys to values of any type.

They have the same methods, and contracts of the same form; one set of definitions and lemmas, for keys in any order, serves both.

## The map of byte strings

It is ordered as `&[u8]` is. It has `new`, `len`, `is_empty`, `get`, `insert`, `remove` and `range`.

It is a tree of nodes, each a leaf or a branch. A leaf is one 4 KiB page of bytes that holds its entries in key order, with no pointers in it. Inside a page the values lie side by side, apart from the keys, so a scan that reads only values reads little else. A branch keeps its children in order with a separator between each pair. The separators are in one 4 KiB page of bytes too, each cut to the shortest string that tells its two neighbours apart when it is made, and the children are in a `Vec`. A node whose entries or separators no longer fit its page splits in two: its parent takes the new half, and a root that splits gets a new root above it, so the tree grows to any depth. When a node below the root is left with fewer than 1024 bytes of entries or separators, it merges with a neighbour, splitting the result again if it is too full; a root branch left with one child gives way to it, so the tree shrinks too. A removal can also split a branch, when a merge below it swaps a separator for a longer one.

Beside each page is a row of heads: four bytes of each of its keys, taken after the bytes that the keys share. A search looks there first, side by side in a line or two of memory. The heads are proved right, so they say where a key goes, but for the keys in the page whose head is the same as its own; one look at a key in the page checks that the searched key shares the skipped bytes too. Keys that don't share a beginning, or that differ later than those four bytes, make the heads less use, never wrong.

A key and its value may take at most 1014 bytes together. `insert` requires this in its contract, so a caller must prove it, and nothing is checked at run time.

Contracts see the map as the list of its entries, `(key, value)`, in ascending key order:

- `get(k)` lends the value at `k` in that list, as an `Option<&[u8]>`.
- `insert(k, v)` copies `k` and `v` in and returns the old value, leaves exactly the old list with `(k, v)` put in its place, and grows `len` by one exactly when `k` was new.
- `remove(k)` returns the removed value, leaves exactly the old list without `k`'s entry, and shrinks `len` by one exactly when `k` was there.
- `range(lo, hi)` is an `Iterator` that lends exactly the entries with `lo ≤ key < hi`, in key order, one at a time, as `(&[u8], &[u8])`; nothing is copied. It goes down to the leaf where `lo` belongs and keeps the path it came down as a stack: for each branch above its leaf, its separators and a slice of the children after the one it went into. When its leaf runs out it takes the next child of the innermost level that has one left, and goes down that child to its leftmost leaf. The innermost level is kept beside the stack, so moving along one branch doesn't touch the stack. As it takes a child whose keys are all below `hi`, it also reads the length of the leaf after it, if there is one in that branch, so that the processor fetches that leaf meanwhile. It compares one key a leaf with `hi`, the separator after it or else its last key: if that shows the whole leaf to be in range, no other key is compared. Its contract is std's iterator contract: each `next` returns the first entry still in range, and `None` once there are none.
- `len()` is the list's length, and `is_empty()` says whether it's zero.

Invariants that hold after every operation:

- Each leaf's page is well formed and its keys ascend.
- In each branch the separators fence the children: every key in a child is at least the separator before it and below the one after it, every separator in it is between those two, and there is one more child than separators. So `get`, `insert` and `remove` go down one path.
- In each branch the children have the same height, so every leaf is the same distance from the root.
- Each branch's page of separators is well formed.
- Below the root, each leaf has at least 1024 bytes of entries, and each branch at least 1024 bytes of separators (counting 6 bytes of bookkeeping each). After a removal, or an insert that replaces a value with a shorter one, leaves a child with too little, it is merged with a neighbour and split again if that makes it too full; a root branch with one child is replaced by that child.
- The map's stored count is the number of entries, so `len` takes constant time.

## The map from `u64` keys

A node is one block of memory. A leaf has a row of 64 slots for keys and one of 64 for values, and a branch one of 64 for separators and one of 64 for children, so a lookup follows one pointer a level. A node keeps up to 63 entries or children and splits at 64; below the root it merges with a neighbour when it has fewer than 16. So a leaf of `u64` values takes about 1 KiB however full it is, and large values are better boxed: a leaf has room for 64 of them from the start. `get` takes a `u64` and lends the value, `insert` takes the value and returns the old one, and `range` lends `(&u64, &V)`. `insert` requires nothing. The invariants are those above, with counts in place of bytes.

## Speed

Against Rattle's own `BTreeMap<Vec<u8>, Vec<u8>>`, with random keys and 8-byte values, in nanoseconds (the best of 5 interleaved runs at a million keys and of 20 to 25 at 100,000, on a shared machine, which was busier than usual for the million, so read them as rough):

| 1,000,000 keys | 8-byte keys: this map | `BTreeMap` | 72-byte keys: this map | `BTreeMap` |
|---|---|---|---|---|
| insert | 415 | 822 | 780 | 1313 |
| get | 299 | 832 | 600 | 1181 |
| remove | 374 | 719 | 667 | 1160 |
| range of 100 | 881 | 1748 | 1587 | 3454 |
| range of 10,000 | 55,491 | 87,897 | 102,236 | 109,860 |
| memory of the whole process | 46 MB | 107 MB | 143 MB | 213 MB |

| 100,000 keys | 8-byte keys: this map | `BTreeMap` | 72-byte keys: this map | `BTreeMap` |
|---|---|---|---|---|
| insert | 168 | 293 | 311 | 460 |
| get | 81 | 227 | 191 | 451 |
| remove | 134 | 231 | 229 | 398 |
| range of 100 | 404 | 772 | 793 | 1300 |
| range of 10,000 | 25,217 | 33,077 | 32,860 | 29,256 |

The tables above are from before ranges were last sped up. Ranges timed by themselves, at 100,000 keys (the best of 13 interleaved runs; `bazel run //bench -- 100000 strings 64 back now 100`, and `btree` for the other), for this map as it was, as it is, and `BTreeMap`:

| 100,000 keys | 8-byte keys: before | now | `BTreeMap` | 72-byte keys: before | now | `BTreeMap` |
|---|---|---|---|---|---|---|
| range of 10 | 276 | 246 | 510 | 520 | 464 | 1004 |
| range of 100 | 600 | 452 | 1039 | 870 | 918 | 1571 |
| range of 10,000 | 22,077 | 8984 | 31,696 | 30,903 | 20,225 | 23,715 |

At a million keys a range of 10,000 takes 17,872 with 8-byte keys, against 38,929 before and 90,599 for `BTreeMap`. With 72-byte keys all three take about 75,000: there the time goes into waiting for memory. The step from one entry to the next is inlined, so a caller that doesn't look at the keys doesn't pay for finding them, and it reads the leaf's bytes without going through the leaf.

Keys that share a long start have long separators, and a range no longer compares one for each leaf. Ranges of 10,000 at 100,000 keys (the best of 5 to 7 interleaved runs):

| keys | before | now | `BTreeMap` |
|---|---|---|---|
| 72 bytes | 20,043 | 16,806 | not timed in this run |
| 208 bytes | 53,932 | 28,153 | 28,220 |
| 508 bytes | 195,964 | 70,140 | 27,823 |

Very long keys are still this map's weak spot: about five or six of 508 bytes fit in a page, so a range visits a page for every few entries, where `BTreeMap` never looks at the keys.

The 72-byte keys all share their first 64 bytes, the worst case for separators, which then can't be cut short. This map is ahead except on long ranges of long keys at a million, where the two are about level. These ranges read only the values. For a caller that reads the keys too, ranges of 10,000 at 100,000 keys take 39,511 against 59,862 with 72-byte keys, and 15,072 against 45,892 with 8-byte ones. With long keys that differ at the front, this map's lead at `insert` is smaller (283 against 339 at 100,000 keys; `remove` is 238 against 299). `bazel run //bench -- 1000000 strings 64 back` runs the 72-byte case, and `strings 0 back` the other.

With random `u64` keys and `u64` values, in nanoseconds (the best of 55 interleaved runs, 41 for the smaller size; `bazel run //bench -- 1000000 flat now`, and `btree` for the other):

| | 1,000,000 keys: map from `u64` | `BTreeMap<u64, u64>` | 100,000 keys: map from `u64` | `BTreeMap<u64, u64>` |
|---|---|---|---|---|
| insert | 127 | 143 | 62 | 68 |
| get | 101 | 121 | 23 | 28 |
| get, each depending on the last | 299 | 326 | 63 | 65 |
| sum of 100 in a row | 434 | 556 | 150 | 159 |
| sum of 10,000 in a row | 10,475 | 19,342 | 4636 | 8201 |
| remove | 153 | 160 | 59 | 58 |

These are best runs because the machine was busy, above all at the larger size, where in a quiet sitting both maps are faster; read them as rough. Sums of 100 at the smaller size, timed by themselves, take 137 against 153. `insert` and `remove` go down once, in a loop, and touch only one leaf; only when that leaf would have to split or merge do they start again and change the branches on the way back up. A search looks at a whole row of 64, whose unused slots hold the largest number, in two rounds of probes, the last key of each eight and then one eight. The probes of a round don't wait for each other, and no branch depends on the key. `get` takes three rounds of fewer probes instead, which is faster when nothing waits for the answer, as then the processor works on several gets at once. Making room in a row for a small item takes the same steps wherever the item goes, so the processor has nothing to guess wrong there either. A range looks at the last key of each leaf: if it is in range, so is the whole leaf, and no other key is compared. As it enters a leaf it also reads a little of the next, so that the processor fetches that one meanwhile, if the range goes that far. It keeps no level of the tree that lies past its end, so a short one usually needs no memory of its own.

[Get after insert](docs/get-after-insert.md) tells in words why a `get` after an `insert` gives the value that was put, and says where each step of the proof is.

See `CLAUDE.md` for the plan.

## Building

1. Build the Rattle compiler, as [its README](https://github.com/anthropics/rattle/blob/main/rattle/README.md#building-from-source) says. This takes hours.
2. Tell Bazel where Rattle is, in a `user.bazelrc` here (not committed):

   ```
   common --override_module=rattle=/path/to/rattle/rattle
   ```

3. Check the proofs and run the tests:

   ```sh
   bazel build //:bplustree        # proves everything
   bazel run //:bplustree.dev      # faster, and lists the open goals
   bazel test //:bplustree_test    # runs the #[test] functions
   ```

   If `bcr.bazel.build` is out of reach, add `common --registry=https://raw.githubusercontent.com/bazelbuild/bazel-central-registry/main/` to `user.bazelrc` as well.
