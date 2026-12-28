---
name: ae-work
description: Implement a concrete request or plan. Use for building or changing code; use ae-debug when the main problem is discovering why something fails.
---

# Work

Implement the complete requested behavior using existing patterns. Check `docs/solutions/` for relevant project lessons and preserve unrelated user changes. Remove complexity when that is simpler than extending it. Ask only when a missing product decision would materially change the result; otherwise state the assumption and continue.

**Size.** Before writing code for a non-trivial change, look for a library feature, project pattern, or existing code that already does the job. Then tell the user in a few lines what you will reuse, which files you will touch, and about how many lines of code it takes, and continue without waiting for approval. If you plan custom code, say why nothing existing fits. Small, obvious changes skip this. The line count is what you check the growing diff against: when the work goes well past it, stop adding code and look for a smaller design before continuing.

**Verification.** Reuse existing coverage for the changed acceptance behavior. Where it is missing, add the smallest meaningful test or direct check that would detect an incorrect result. Run required repository checks, and repeat them only after relevant changes or conflicting evidence.

**Architecture.** When architecture changes, update or create every affected current-state C4 artifact under `docs/architecture/`. Each view is one Markdown file with its scope, one Mermaid block, and a verification basis: the code, configuration, or checks inspected at a named implementation revision.

**Plan.** If an Implementation Plan guided the work, mark only criteria supported by evidence complete, leave the others open with the missing check named, and record the architecture result.

**Review.** Follow the request's review disposition. If it has none, run `ae-review` only when a named material risk remains after the direct checks: a trust or security boundary, irreversible data change, concurrency, a public contract that changes for existing consumers, a broad cross-module refactor, or conflicting evidence. Skip review for low-risk, well-covered changes.

The user's request defines whether planning, review, browser work, and Git operations join implementation. Report what changed, what was checked, which architecture artifacts changed, and any real limitation.

Load a recipe from `recipes/` when the request matches it:

- [`autonomous.md`](recipes/autonomous.md) for explicitly hands-off delivery;
- [`optimize.md`](recipes/optimize.md) for measurable improvement;
- [`simplify.md`](recipes/simplify.md) for behavior-preserving cleanup;
- [`polish.md`](recipes/polish.md) for interactive UI refinement;
- [`dogfood.md`](recipes/dogfood.md) for real-flow product use;
- [`worktree.md`](recipes/worktree.md) for isolation.
