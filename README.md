# cl-hnsw

A planned portable approximate nearest-neighbour index for Common Lisp,
using Hierarchical Navigable Small World graphs (HNSW) as described by
Malkov and Yashunin. It stores vectors with keys and finds the k nearest to
a query, with L2, inner-product, cosine or custom distances, deletion,
filtered search, and a portable binary save format. It is plain ANSI Common
Lisp with no CFFI and no database server.

**Status: pitch only. No code yet.** The pitch is the starting point for
building the library later with Claude Code.

- [PITCH.md](PITCH.md): the approved pitch, with the design, scope,
  portability approach and assumptions.
- [BUILD-PLAN.md](BUILD-PLAN.md): the implementation plan, as milestones,
  tasks and steps.
- [SURVEY.md](SURVEY.md): the novelty survey (metadata only) of prior art
  in Common Lisp and other languages.

## About this library

The pitch, survey and build plan were written by Claude (Anthropic).
"the Phoeron" Colin J.E. Lupton <thephoeron@protonmail.com> approved the
idea and maintains the project.

## License

MIT. See [LICENSE](LICENSE).
