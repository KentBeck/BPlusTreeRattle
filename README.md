# BPlusTreeRattle

A B+ tree map written in [Rattle](https://github.com/anthropics/rattle), with contracts that the compiler proves. It follows the earlier BPlusTree experiments (Go, Rust, Lean), and aims to stand in for Rattle's own `std::collections::BTreeMap`.

## Status

The map is a tree of nodes, with `new`, `len`, `is_empty`, `get`, `insert`, `remove`, `range` and `cursor`, all proved with no axioms. A node is a leaf or a branch. Keys are `u64`, and values have any type `V`. A leaf holds a sorted `Vec` of keys and a `Vec` of values. A branch keeps its children in order with a separator between each pair. A leaf with more than 64 entries, or a branch with more than 64 children, splits in two: its parent takes the new half, and a root that splits gets a new root above it, so the tree grows to any depth. When `remove` leaves a node below the root with fewer than 32 entries or children, it merges that node with a neighbour, splitting the result again if it has more than 64; a root branch left with one child gives way to it, so the tree shrinks too. Contracts see the map as the list of its entries, `(key, value)`, in ascending key order:

- `get(k)` lends the value at `k` in that list, as an `Option<&V>`.
- `insert(k, v)` moves `v` in and returns the old value, leaves exactly the old list with `(k, v)` put in its place, and grows `len` by one exactly when `k` was new.
- `remove(k)` returns the removed value, leaves exactly the old list without `k`'s entry, and shrinks `len` by one exactly when `k` was there.
- `range(lo, hi)` returns exactly the entries with `lo ≤ key < hi`, in key order, copying them, so for now it needs `V: Copy`. Each branch starts at the child where `lo` goes and stops at the first separator that isn't below `hi`, so it visits only the children that can hold keys in range. Within a leaf it starts where `lo` belongs and stops at the first key that isn't below `hi`.
- `cursor(lo, hi)` is an `Iterator` that lends the same entries one at a time, as `(&u64, &V)`, with no copying and no `V: Copy`. It keeps the path it came down as a stack: for each branch above its leaf, a slice of the separators and a slice of the children after the one it went into. When its leaf runs out it pops a level, pushes back the rest of it, and goes down that level's first child to its leftmost leaf. It stops at the first key that isn't below `hi`. Its contract is std's iterator contract: each `next` returns the first entry still in range, and `None` once there are none.
- `len()` is the list's length, and `is_empty()` says whether it's zero.

Invariants that hold after every operation:

- Each leaf's keys ascend, and it has as many values as keys.
- In each branch the separators fence the children: every key in a child is at least the separator before it and below the one after it, every separator in it is between those two, and there is one more child than separators. So `get`, `insert` and `remove` go down one path.
- In each branch the children have the same height, so every leaf is the same distance from the root.
- Below the root, each node has at least 32 entries or children; nodes split above 64. After a removal leaves a child with too few, it is merged with a neighbour and split again if that makes it too full; a root branch with one child is replaced by that child.
- The map's stored count is the number of entries, so `len` takes constant time.

None of these looks at a value. Rattle asks a generic type to prove that, since its invariants and the size that bounds `get`'s recursion are read with whatever reader `V` has; `proofs/Shapes.antt` proves it once for nodes and branches, which read each other, by erasing values. See `CLAUDE.md` for the plan.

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
