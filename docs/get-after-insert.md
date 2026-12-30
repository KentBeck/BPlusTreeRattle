# Get after insert

**Claim.** If `insert(k, v)` returns, then `get(k)` gives `v`, and `get` of any other key gives what it gave before.

This page is the proof in words. The computer checks the real one each time the project builds; a table at the end says where each step lives. We follow the map from byte strings (`src/lib.rt`).

## Why it needs a proof

`insert` and `get` each walk down a tree. `insert` may split a leaf, move a separator into the parent, split that too, and grow a new root. A later `get` walks down a differently shaped tree and has to end up at the one leaf that holds `k`.

Reasoning about the two walks together would be painful. So we never do. We compare each of them, separately, with something simple.

## The idea: forget the tree

Read a tree's leaves from left to right and you get a list of entries, in key order. Call it the tree's **list**.

```
              [ m ]
             /     \
   b:1 d:2 f:3     m:4 p:5        list:  b:1 d:2 f:3 m:4 p:5
```

Two operations on plain lists say what we want from the map:

- **`put k v`** walks along the list. At the first key larger than `k`, it places `k:v` just before it. If it meets `k` itself, it replaces the value. If it reaches the end, it adds `k:v` there.
- **`find k`** walks along the list and gives the value of the first entry whose key is `k`, or nothing.

The proof then has three parts:

1. On lists, `find` after `put` behaves as claimed.
2. `insert(k, v)` turns the tree's list into `put k v` of that list, whatever happens to the tree's shape.
3. `get(k)` gives `find k` of the tree's list.

Together: after the insert the list is `put k v` of the old one (2), so `get` gives `find` of that (3), which is `v` for `k`, and the old answer for any other key (1).

## Part 1: lists

**The key we put.** Walk along with `put`. Every entry it passes has a key other than `k`, so `find` passes it too. Where `put` stops, it leaves an entry with key `k` and value `v`, and that is the first one `find` meets. So the answer is `v`.

**Any other key `j`.** `put` changed at most one entry, and that entry has key `k`. Since `j` isn't `k`, `find j` steps over it, both before and after. Everything else is as it was, in the same order, so the answer is too.

Neither argument needs the list to be sorted. The order matters only in what follows.

## The promise the tree keeps

Parts 2 and 3 go down one path and ignore the rest of the tree. That is right only because of a promise that every branch keeps, its **fences**:

> Every key in a child is at least the separator on its left, and below the separator on its right.

(The first child has no separator on its left, and the last none on its right.)

In the picture, every key left of `m` is below `m`, and every key right of it is at least `m`.

To look for `k`, a branch picks the child whose fences `k` lies between. Then:

- every key in the children to the left is smaller than `k`;
- every key in the children to the right is larger than `k`.

So **if `k` is anywhere under this branch, it is in the chosen child.** Call this the *one-child fact*. Both remaining parts rest on it.

## Part 3: `get` gives `find`

We take part 3 first, because it's shorter. The argument is by induction: we assume the claim for the nodes below, and show it for this one.

**At a leaf.** The keys ascend, and a binary search ends in one of two ways. Either it lands on `k`, with only smaller keys before it, and then that entry is the first with key `k`, which is what `find` gives. Or it finds a gap, with only smaller keys before it and only larger ones after, and then `k` isn't there and `find` gives nothing.

**At a branch.** The branch's list is its children's lists, one after another. By the one-child fact, `find k` steps over everything left of the chosen child, and if it gets past that child it finds nothing on the right. So `find k` of the whole list is `find k` of the chosen child's list. That is what `get` returns, by the induction.

Each step goes to a node with fewer nodes below it, so `get` always finishes.

## Part 2: `insert` does `put`

Again by induction, from the leaf up.

**At a leaf.** The same search finds where `k` is or belongs. If it is there, the old entry is taken out and the new one goes in at the same place. If not, the new entry goes in the gap. Either way the leaf's list is now `put k v` of the old one.

**If the leaf is too full,** its entries, new one included, are dealt out in order to two leaves. The two lists end to end are still `put k v` of the old list. Splitting moves entries; it doesn't change the list.

Say a leaf holds three entries, and we insert `e:9` in the tree above:

```
              [ e  m ]
             /   |    \
      b:1 d:2  e:9 f:3  m:4 p:5   list:  b:1 d:2 e:9 f:3 m:4 p:5
```

**At a branch.** By the one-child fact, `put k v` of the whole list steps over the children on the left, and stops before it gets past the ones on the right. So it changes only the chosen child's part. That is the child `insert` went into, and by the induction its part is now `put k v` of what it was. The other parts weren't touched.

**Tidying up afterwards.** The branch may gain a child, merge two children that got too light (a new value can be shorter than the old one), or split in two. Each of these moves whole runs of entries between neighbours, in order. Each is proved to leave the list as it is.

**At the root.** If the root splits, a new root is put over the two halves. Its list is theirs, end to end: the same list again.

## The promise survives

We used the fences of the old tree. The next `get` or `insert` will need them of the new one, so `insert` has to keep them.

**The changed child stays inside its fences.** Its keys are the ones it had, which were inside, and perhaps `k`. And `k` was sent to this child exactly because it lies between those fences.

**A split leaf gets a good separator.** We choose the shortest string that is above the left half's last key and at most the right half's first key. In the example that is `e`, between `d` and `e`. Because the keys ascend, it is above every key on the left and at most every key on the right. That is what a fence must be, and it lies between the old fences too.

**Merging neighbours** removes the separator between them, so their keys only get more room. If two merged leaves are too much for one, they are split again, with a separator chosen as above. **Splitting a branch** moves one of its separators up to the parent, where it still stands between the same keys.

A new map is one empty leaf, which breaks no promise, and `remove` keeps the fences as well. So they hold in every map you can have. In Rattle they are part of the branch's type: code that could break them doesn't build.

## What this does and doesn't say

- **It says "if `insert` returns".** `get` is proved to finish. `insert` isn't, so its contract speaks of the calls that return. That every call returns is not proved.
- **It covers entries of up to 1014 bytes,** key and value together. `insert` requires that, and Rattle makes the caller prove it.
- **It starts from a leaf's list of entries.** That the 4096 bytes of a page really hold that list is a proof of its own, not told here.
- **It trusts** Rattle's compiler and proof checker, and the parts of its library that are taken as given. This project adds no axioms.

The map from `u64` keys (`src/numbers.rt`) has the same contracts, so the claim holds for it too, with any type of value and no limit on size. Part 1 is literally the same proof. The rest uses the same facts about fences, but its code takes a shortcut when nothing has to split.

## Where each step lives

| Step | Checked as | File |
|---|---|---|
| `find` and `put` on lists | `find`, `put` | `specs/Keyed.antt` |
| Part 1, the same key | `find-put-same` | `proofs/EntriesK.antt` |
| Part 1, another key | `find-put-other` | `proofs/EntriesK.antt` |
| The fences | `Fenced` | `specs/Keyed.antt` |
| The one-child fact | `fenced-view` | `proofs/BranchK.antt` |
| Part 3, a leaf | `find-hit`, `find-miss` | `proofs/Cells.antt` |
| Part 3, a branch | `fenced-find` | `proofs/BranchK.antt` |
| Part 3, the induction | `impl-Node-get-returns` | `proofs/Nodes.antt` |
| Part 2, a leaf | `put-hit`, `put-miss` | `proofs/Cells.antt` |
| Part 2, a branch | `fenced-put` | `proofs/BranchK.antt` |
| Part 2, the induction | `impl-Branch-insert-returns-clause-puts` | `proofs/Settle.antt` |
| Part 2, tidying up | `settle`'s contract, clause `all` | `src/lib.rt` |
| Part 2, a new root | `new_root-returns` | `proofs/Nodes.antt` |
| The changed child stays inside | `stays-put` | `proofs/BranchK.antt` |
| A split leaf stays inside | `leaf-splits` | `proofs/BranchK.antt` |
| The branch's fences survive | `fenced-set`, `fenced-split` | `proofs/BranchK.antt` |

The last step, putting the three parts together, is replacing equals by equals with the contracts of `insert` (clause `puts`) and `get` in `src/lib.rt`.
