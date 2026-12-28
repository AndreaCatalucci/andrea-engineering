---
name: ae-plan
description: See how a settled solution lands in this codebase. Use for multi-step work or slicing delivery.
---

# Plan

Check `docs/solutions/` for relevant project lessons. Resolve choices whose wrong answer would cause meaningful rework, from evidence where possible or by asking one focused question. Defer the rest.

Answer atomic work inline. Write multi-step work to one canonical Implementation Plan under `docs/plans/`, covering:

- the desired outcome, the relevant current code, and the gap between them;
- the fewest vertical slices that deliver observable behavior on existing seams, each with acceptance criteria and the cheapest meaningful verification;
- done criteria;
- **Architecture**, in every plan: current `docs/architecture/` references or `None`; intended boundary or relationship changes, or `No architecture change`; affected invariants; and artifacts `ae-work` must update or create. A material change may include a target Mermaid C4 diagram. Repository architecture artifacts keep describing verified current state.

Start with a walking skeleton when no end-to-end path exists. Name a spike only when its result could change the implementation, and list deferred decisions only when they affect the work. Point to code and earlier artifacts rather than restating them.
