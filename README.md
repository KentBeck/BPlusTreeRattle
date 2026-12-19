# BPlusTreeRattle

A B+ tree map written in [Rattle](https://github.com/anthropics/rattle), with contracts that the compiler proves. It follows the earlier BPlusTree experiments (Go, Rust, Lean), and aims to stand in for Rattle's own `std::collections::BTreeMap`.

## Status

Step 1: the map is a single leaf (sorted `Vec`s of `u64` keys and values), with `new`, `len`, `get` and `insert`. Its contracts say what each does to the map's model, a function from keys to values. **The proofs haven't been checked yet**, because the Rattle compiler was still being built when they were written.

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
   ```
