# Build plan: cl-hnsw

The implementation plan from [PITCH.md](PITCH.md), arranged as milestones,
the tasks in each milestone and the steps in each task. Each milestone waits
for the maintainer's approval before it starts. Choices the pitch leaves open
(its "Assumptions" section) are marked as such and wait for the maintainer.

## Milestone 0: Novelty survey

Done on 2026-12-15 (metadata method); see [SURVEY.md](SURVEY.md).

## Milestone 1: Skeleton

1. Set up the build environment.
   - Install SBCL and Quicklisp in the maintainer's preferred order.
   - Load cl-falsify from source.
2. Lay out the system.
   - Write the `.asd` with the main system and a `/tests` system using cl-falsify.
   - Define the packages and the condition hierarchy.
   - Open choice (pitch Assumption 6): the seeded random source, a small built-in generator or cl-isaac.
3. Start the documentation.
   - Add `docs/` stubs for the hand-written Markdown API docs.

## Milestone 2: Distances and exact search

1. Distances.
   - L2, inner product, cosine, and any function of two vectors.
   - `(simple-array single-float (*))` vectors by default, `double-float` as an option.
2. Exact search.
   - Brute-force k-NN (`exact-search`), the fallback for small sets and the test oracle.
3. Property tests.
   - Symmetry and zero self-distance for metrics.
   - Cosine on normalised vectors gives the same ranking as inner product.

## Milestone 3: Graph and insertion

1. Index.
   - `make-index` with `:dimensions`, `:distance`, `:m` (default 16), `:ef-construction` (default 200) and `:seed`.
   - A key per vector (any `eql`-comparable object, or an integer label).
2. Insertion and search, after the paper.
   - Layer assignment: a random top layer per element from an exponential distribution.
   - Greedy descent through the upper layers, and a beam search of width `ef` on each layer.
   - Simple neighbour selection first.
   - `add`, `add-many` and `search` (k nearest, with `:ef` per query, `ef` ≥ k).
3. Invariants as cl-falsify properties.
   - Degree limits, every node reachable from the entry point, links only within a layer.

## Milestone 4: The heuristic and pruning

1. Neighbour selection.
   - The paper's neighbour-selection heuristic.
   - Link pruning when a node exceeds its degree limit.
2. Recall tests against brute force.
   - Random, clustered and duplicate-heavy data.
   - Target from pitch Assumption 4: recall@10 ≥ 0.95 at default settings, and exact results whenever `ef` is at least the number of stored vectors.

## Milestone 5: Deletion and filtering

1. Deletion.
   - `remove` marks a vector deleted; it is excluded from results and its slot is reusable.
2. Filtering.
   - A `:filter` predicate on search.
3. Properties.
   - Deleted or filtered-out keys never appear in results.

## Milestone 6: Save and load

1. Format.
   - Specify a portable, versioned binary format (octets, big-endian header) in `docs/format.md`.
   - Write it with plain `write-byte`.
2. Tests.
   - Round-trip properties: the same results after load.
   - A cross-implementation check in CI: write on SBCL, read on the others.

## Milestone 7: Speed and docs

1. Speed.
   - Type declarations for the inner distance loops.
   - A small benchmark: vectors per second, and recall against `ef`.
2. Documentation.
   - README, with an "About this library" section crediting Claude as author and the maintainer.
   - Hand-written Markdown API docs in `docs/`.
   - An example with cl-embeddings.
