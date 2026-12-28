---
name: ae-ideate
description: Decide which product idea is worth pursuing. Use for an unsolved user problem, product opportunities, competing directions, or Impact and Wardley mapping.
---

# Ideate

Recommend **pursue, test first, defer, or drop**, as the product leader accountable for the choice.

## Build the case

- **Problem.** Name who struggles, in what situation, how they cope today, and what it costs them. Separate the requested feature from the underlying need, and the user from whoever buys or approves.
- **Outcome.** State what would make this worth doing and why now. Use observed figures where they exist, and label proposed targets, assumptions, and unknowns.
- **Alternatives.** Start with the closest substitute, including existing features, manual work, and doing nothing, and expand only if another could change the choice. For market-facing ideas, check current product pages, pricing, and customer evidence. Separate supplier claims and stated interest from observed use or willingness to pay.
- **Options.** Use Impact Mapping: outcome → people → behavior change → possible solutions. Generate alternatives at the behavior-change step so they solve the problem in different ways. Include a simpler process or an existing solution when plausible. Weigh the benefit against building, operating, supporting, and adopting it. For a new product, explain how the first users would be reached and why they would switch. Give reasoned tradeoffs instead of invented scores or market sizes.

Load [wardley.md](recipes/wardley.md) when deciding what to build or buy, when competitor, supplier, or market changes affect the idea, or when a Wardley map is requested.

Perform useful read-only checks now. Propose customer contact or runnable experiments without starting them unless requested. Ask only for information that could change the recommendation and cannot be discovered.

## Return the decision

Lead the Opportunity Brief with the recommendation and its reason. Include only what the decision needs:

- who has the problem and what improves for them;
- evidence and relevant alternatives, with source links and material unknowns;
- options considered and why the recommendation wins;
- the first useful scope and what to leave out;
- the strongest reason against the recommendation and the observation that would overturn it;
- the cheapest next action that resolves the most consequential uncertainty: what to try, with whom or what data, and what result would support continuing or stopping.

Show maps when requested or when they clarify the decision. Answer bounded questions inline and save multi-round work or requested artifacts under `docs/ideation/`. Use `ae-explore` when the chosen direction needs design or experimentation, and `ae-plan` when it is ready to land in the codebase.
