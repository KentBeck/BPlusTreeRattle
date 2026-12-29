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

Beside each page is a row of guesses: four bytes of each of its keys, taken after the bytes that the keys share. A search looks there first, side by side in a line or two of memory, and then checks the guess against the keys in the page. No contract relies on a guess, so a wrong one costs time and never a wrong answer. Keys that don't share a beginning, or that differ later than those four bytes, make the guesses less use.

A key and its value may take at most 1014 bytes together. `insert` requires this in its contract, so a caller must prove it, and nothing is checked at run time.

Contracts see the map as the list of its entries, `(key, value)`, in ascending key order:

- `get(k)` lends the value at `k` in that list, as an `Option<&[u8]>`.
- `insert(k, v)` copies `k` and `v` in and returns the old value, leaves exactly the old list with `(k, v)` put in its place, and grows `len` by one exactly when `k` was new.
- `remove(k)` returns the removed value, leaves exactly the old list without `k`'s entry, and shrinks `len` by one exactly when `k` was there.
- `range(lo, hi)` is an `Iterator` that lends exactly the entries with `lo ≤ key < hi`, in key order, one at a time, as `(&[u8], &[u8])`; nothing is copied. It goes down to the leaf where `lo` belongs and keeps the path it came down as a stack: for each branch above its leaf, its separators and a slice of the children after the one it went into. When its leaf runs out it pops a level, pushes back the rest of it, and goes down that level's first child to its leftmost leaf. It compares one key a leaf with `hi`, the separator after it or else its last key: if that shows the whole leaf to be in range, no other key is compared. Its contract is std's iterator contract: each `next` returns the first entry still in range, and `None` once there are none.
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

Against Rattle's own `BTreeMap<Vec<u8>, Vec<u8>>`, with random keys and 8-byte values, in nanoseconds (the best of 5 interleaved runs at a million keys and of 25 at 100,000, on a shared machine, so read them as rough):

| 1,000,000 keys | 8-byte keys: this map | `BTreeMap` | 72-byte keys: this map | `BTreeMap` |
|---|---|---|---|---|
| insert | 320 | 555 | 717 | 992 |
| get | 285 | 733 | 520 | 1070 |
| remove | 335 | 722 | 640 | 925 |
| range of 100 | 730 | 2613 | 1459 | 2649 |
| range of 10,000 | 49,223 | 150,708 | 80,351 | 77,089 |
| memory of the whole process | 46 MB | 107 MB | 143 MB | 213 MB |

| 100,000 keys | 8-byte keys: this map | `BTreeMap` | 72-byte keys: this map | `BTreeMap` |
|---|---|---|---|---|
| insert | 165 | 286 | 340 | 455 |
| get | 94 | 235 | 216 | 443 |
| remove | 131 | 222 | 266 | 379 |
| range of 100 | 421 | 747 | 789 | 1363 |
| range of 10,000 | 25,157 | 31,905 | 32,604 | 30,591 |

The 72-byte keys all share their first 64 bytes, the worst case for separators, which then can't be cut short. This map is ahead except on long ranges of long keys, where the two are about level. These ranges read only the values; for a caller that reads the keys too the two are also about level there. With long keys that differ at the front, this map's lead at `insert` is small (274 against 313 at 100,000 keys; `remove` is 209 against 282). `BTreeMap`'s ranges over 8-byte keys at a million ran far slower than in an earlier sitting (76,858 for 10,000 then), so don't read much into that gap. `bazel run //bench -- 1000000 strings 64 back` runs the 72-byte case, and `strings 0 back` the other.

With random `u64` keys and `u64` values, in nanoseconds (medians of 14 interleaved runs, 21 for the smaller size, all in one sitting; `bazel run //bench -- 1000000 flat now`, and `btree` for the other):

| | 1,000,000 keys: map from `u64` | `BTreeMap<u64, u64>` | 100,000 keys: map from `u64` | `BTreeMap<u64, u64>` |
|---|---|---|---|---|
| insert | 187 | 207 | 75 | 75 |
| get | 187 | 164 | 40 | 39 |
| get, each depending on the last | 344 | 472 | 77 | 85 |
| sum of 100 in a row | 749 | 1014 | 224 | 297 |
| sum of 10,000 in a row | 22,703 | 40,611 | 9116 | 14,613 |
| remove | 230 | 226 | 67 | 81 |

The machine is noisy, and was busier than usual in this sitting: read these as rough. The best runs at 100,000 keys, this map and then `BTreeMap`: `insert` 64 and 69, `get` 33 and 30, chained `get` 64 and 71, sums of 100 165 and 172, sums of 10,000 5882 and 8355, `remove` 60 and 60. `insert` and `remove` go down once, in a loop, and touch only one leaf; only when that leaf would have to split or merge do they start again and change the branches on the way back up. A search looks at a whole row of 64, whose unused slots hold the largest number, in two rounds of probes, the last key of each eight and then one eight. The probes of a round don't wait for each other, and no branch depends on the key. Making room in a row for a small item takes the same steps wherever the item goes, so the processor has nothing to guess wrong there either. A range looks at the last key of each leaf: if it is in range, so is the whole leaf, and no other key is compared. As it enters a leaf it also reads a little of the next, so that the processor fetches that one meanwhile.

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
