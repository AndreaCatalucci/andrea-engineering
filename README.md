# Andrea Engineering

Nine engineering skills and one writing skill for Codex, Claude Code, and Grok Build, tuned for GPT-6.3 Astra and Claude Opus 5.6.

| Skill | Purpose |
|---|---|
| `ae-ideate` | Understand demand and alternatives; recommend which product idea to pursue or test. |
| `ae-explore` | A solution direction. Explore how it could work. |
| `ae-plan` | Problem and solution are settled enough. See how it lands in this codebase. |
| `ae-coordinate` | Track delivery state and delegate work with prompts and model recommendations. |
| `ae-work` | Implement a request or plan. |
| `ae-debug` | Find and fix the cause of failing behavior. |
| `ae-review` | Report material problems; use independent perspectives when requested or useful. |
| `ae-ship` | Commit, push, open or update PRs, and monitor them. |
| `ae-learn` | Capture a lesson when the trajectory changes, or garden existing ones. |
| `unslop` | Keep prose for other readers accurate, consistent, and limited to what they need. |

Reach for the skill that matches the current question. A problem with no solution starts at `ae-ideate`. A solution direction to open up starts at `ae-explore`. A settled solution starts at `ae-plan`, which writes an Implementation Plan under `docs/plans/`. A trivial change can start at `ae-work`.

Use only stages that advance the current decision. `ae-explore` includes bounded runnable experiments for prototypes; the catalog has no dependency on an external prototype skill. `ae-work` verifies changed acceptance behavior with existing coverage or the smallest meaningful additional check. `ae-ship` handles Git and PR work; deployment belongs to the user.

`ae-ideate` starts with the user's problem and current alternatives, including competitors and manual work. Impact Mapping connects the desired outcome to behavior changes and ideas. Wardley Mapping helps decide what deserves custom work and what to reuse or buy. The result is a recommendation, a first useful scope, and a next action with a decision criterion.

Invoke `ae-coordinate` explicitly for a large delivery. It turns user-defined scope and available Implementation Plans into a Delivery Map under `docs/delivery-maps/`. The coordinator advances through reconcile, ready, approval, waiting, blocked, and complete states. For each ready packet it chooses whether to reuse a chat or start fresh, explaining why. Focused continuation benefits from retained context; a changed goal or a rabbit hole can warrant a fresh chat with verified facts, failed attempts, and a bounded next question. Ready work receives a complete copyable prompt and a preview of the destination, checkout, code state, model, and reasoning effort. Creation or follow-up delivery waits for explicit approval. Returned reports are verified before dependent work advances.

Each chat needs its own approved preview; general autonomy does not authorize future chat creation. The user can also launch manually or defer. One chat may cover part of one plan or cohesive slices from several plans. The coordinator preserves packet IDs and presents newly unlocked prompts in the same response that reconciles their prerequisites.

Choose the least expensive model likely to meet the acceptance criteria, accounting for retries and rework. New chats can use GPT-6 Luna, GPT-6.1 Terra, GPT-6.2 Sol, or GPT-6.3 Astra, with medium, high, or xhigh reasoning. Justify a premium model against the task. The [dispatch recipe](skills/ae-coordinate/recipes/dispatch.md#recommend-settings) covers task fit, effort, and API cost comparisons.

Verified current architecture lives as Mermaid C4 views under `docs/architecture/`, one Markdown file per view. Implementation Plans reference the starting views and describe their intended architecture delta. `ae-work` updates affected views with the implementation; `ae-coordinate` closes delivery only after the diagrams, code, plans, and evidence agree.

Each `SKILL.md` contains the complete default workflow. Branch-specific behavior lives in a simple `recipes/` file and loads when the request matches it.

## Install this checkout

Install via [`npx skills`](https://www.npmjs.com/package/skills):

```bash
npx skills add AndreaCatalucci/andrea-engineering
```

Restart the agent or begin a new session after refreshing. Existing sessions keep skills already loaded into their context.

## Use

Codex uses `$skill-name`; Claude Code and Grok Build use `/skill-name`.

```text
$ae-work add a timeout to the retry helper
$ae-explore this solution
$ae-ideate is this worth doing
$ae-plan slice the leading concept
$ae-coordinate coordinate these implementation plans
$ae-debug find this regression
$ae-review review the current diff
$ae-ship open a PR
$ae-learn capture what we learned
$ae-learn garden authentication
```

Natural language controls optional behavior. For example, asking `ae-work` for autonomous delivery loads its autonomous recipe; asking `ae-review` to inspect a web flow loads its browser recipe.

## Change a skill

Edit its `skills/<name>/SKILL.md`. Keep the entrypoint focused and put branch-specific behavior in one plainly named file under `recipes/`.

Write down only what the model cannot know or gets wrong without help: artifact paths and formats, approval gates, ownership boundaries, and stopping conditions. Leave out method the model already follows, such as planning, tracing code, or rechecking its work. Before adding a rule, run the task without it on Astra and Opus and confirm the failure. The vendor guides list current behavior worth steering: [GPT-6.3 Astra](https://developers.openai.com/api/docs/guides/latest-model) and [Claude Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6).

## License

MIT. See [LICENSE](LICENSE).
