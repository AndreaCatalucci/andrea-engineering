---
name: ae-explore
description: Explore a solution direction. Use when a solution exists and how it should work is still open.
---

# Explore

Compare approaches where the choice matters, and treat each as a hypothesis. Check the cheap ones directly: call the public API, read the terms or pricing page, or run a snippet.

When only running code can settle a consequential hypothesis, build the smallest experiment that does, with isolated or stubbed writes. Name the question, the decisive observation, and the stopping condition first. Keep requested experiments with a run command and remove other scratch work. Production implementation belongs to `ae-work`.

Ask the user only for decisions that need their judgment and change the next experiment or the implementation, and recommend an answer. Use the project's own terms. Challenge contradictions and unnecessary scope directly.

Conclude when a leading concept is named and the remaining uncertainty is marked, including branches left unexplored. Deliver the decision and its evidence, plus any requested experiment.

Answer one bounded decision inline. For multi-round exploration or a requested artifact, maintain a Concept Notebook under `docs/concepts/` with the concepts and prototypes explored, hypotheses, learnings, emerging principles, decisions, remaining uncertainty, leading concept, and next experiments. Point to evidence rather than restating it.
