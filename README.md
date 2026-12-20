# BPlusTreeRattle

A B+ tree map written in [Rattle](https://github.com/anthropics/rattle), with contracts that the compiler proves. It follows the earlier BPlusTree experiments (Go, Rust, Lean), and aims to stand in for Rattle's own `std::collections::BTreeMap`.

## Status

Step 1 is proved: the map is a single leaf (sorted `Vec`s of `u64` keys and values), with `new`, `len`, `get` and `insert`. Their contracts say what each does to the map's model, a function from keys to values, and `bazel build //:bplustree` proves them all, with no axioms. The leaf's invariant, that its keys ascend and that it has as many values as keys, is proved to hold after every operation.

Not yet promised: what `insert` does to `len`.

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
