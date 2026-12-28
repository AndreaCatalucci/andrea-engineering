# Dispatch

Use in `ready` state. A packet is complete only when another agent can execute it without the coordinator's conversation history.

## Choose reuse or fresh

Inspect the existing chat's recent work, unresolved assumptions, and checkout, then state the choice and its reason in the preview. Honor an explicit user choice.

| Choice | When it helps |
|---|---|
| Reuse | The goal and approach remain valid, and retained context helps the next bounded step, such as finishing an interrupted implementation or applying review findings. Its checkout, ownership, and fixed settings still fit. |
| Fresh | The goal is distinct, needs independent judgment, or the old chat is in a rabbit hole: repeated attempts add no evidence, or disproved assumptions keep driving changes. A long chat or one failed check alone is not a reason. |
| Wait or unblock | An active executor is still making progress, or access, approval, or an external dependency is the blocker. Resolve that before dispatch. |

For a fresh start, hand off only inspected facts: goal and constraints, current revision and local changes, verified facts, failed attempts and what they ruled out, open questions, and a decisive next check with a stopping condition. Start a new conversation instead of forking the old history, and preserve its code and evidence. If a second fresh attempt stalls, reconcile the question before proposing another.

## Recommend settings

For new chats, choose the least expensive model likely to meet the acceptance criteria, accounting for retries, with `medium`, `high`, or `xhigh` reasoning. Respect the user's choice within this set.

| Model | Relative cost | Good fit | Starting effort |
|---|---:|---|---|
| GPT-6 Luna (`gpt-6-luna`) | 1× | Mechanical edits, scoped documentation, small fixes with a known approach and decisive checks | `medium` |
| GPT-6.1 Terra (`gpt-6.1-terra`) | 10× | Visual reasoning, browser and application workflows, revising supplied material, scoped fixes with clear checks | `medium` |
| GPT-6.2 Sol (`gpt-6.2-sol`) | 20× | Default for features, refactors, and debugging in an existing codebase | `medium`; `xhigh` for multistep work that needs testing and revision along the way |
| GPT-6.3 Astra (`gpt-6.3-astra`) | 80× | Bugs across services, interfaces built from a mockup, conflicting evidence, long workflows with many dependent decisions | `medium`; `xhigh` for deeply coupled constraints |

Costs compare [OpenAI list prices](https://developers.openai.com/api/docs/models) checked on 2026-12-28, for equal uncached input and output at base Standard rates: Luna $0.10/$0.50 per million tokens, Terra $1/$5, Sol $2/$10, Astra $8/$40. They are a comparison aid, not Codex host pricing. Task fit follows OpenAI's [model selection guide](https://developers.openai.com/api/docs/guides/model-selection). Refresh both when using them in a later session.

Justify a premium model or higher effort with facts known before launch: scope, interacting constraints, ambiguity, and required depth. A label such as "security", or an earlier failed attempt, is not enough.

Verify model and effort availability through the host's catalog or tool metadata; API availability does not establish it. If it cannot be verified, prepare the prompt, mark the settings unresolved, and do not fall back to another model or host default.

A reused chat keeps its existing settings, including an older model that still fits. If they do not fit, propose a fresh chat.

## Keep task addresses

`threadId` and `hostId` identify the coordinator and executor in every prompt, report, and ledger row. Titles are display labels: never address a message by title or guess an ID. Take the executor address from the ledger or a verified host result. For a new chat, record the address the host returns; a queued `clientThreadId` is not yet a ready `threadId`. Look up a chat only when its address is missing, fails, or conflicts with host evidence, and keep the predecessor's address after a replacement.

Mark an address that cannot be established `unresolved`, continue authorized work, and leave the message copyable for manual delivery. Omit `hostId` only when the tool's documented default reaches the intended task.

## Write the prompt

Output one fenced text block per packet with every field filled or `None`. Use the host's skill invocation syntax. Keep launch settings outside the prompt so executors do not mistake them for runtime controls.

```text
Goal: <concrete outcome and why it matters, understandable without the plan>

Use $<execution-skill>.

Packet: <stable ID>
Repository: <source project path; work in the checkout assigned to this chat>
Read: <repository-relative plan paths and exact slices or sections, or scope and evidence for an unplanned gap>
Deliver: <behavior changes or artifacts>
Done when: <observable conditions and required evidence proving the goal>
Write scope: <expected code, plan, and architecture paths>
Dependencies and compatibility: <satisfied prerequisites; compatible or conflicting packet IDs>
Authorization: <inherited permissions; local or Git stopping point; deployment handoff to the user if needed>
Review: <none, or concrete questions with selected perspectives>
Coordinator: threadId=<verified ID>; hostId=<verified ID, or unresolved>; title=<display title>
Executor: threadId=<verified ID, or resolve from your current-task context at startup>; hostId=<verified ID, or unresolved>

Complete this outcome, including adjacent changes it requires, and record
discovered gaps in the cited plan. Before editing outside the write scope while
other packets are outstanding, return the proposed expansion to the coordinator
and continue independent work. If something blocks part of the goal, finish the
rest and report the unmet criteria and what would unblock them.

Return a copyable report with: packet ID; both addresses; goal status (achieved
or unmet); evidence for each Done when criterion; changed files or commits;
exact checks and results; architecture artifacts and their verification;
updated plan sections or decision artifacts; and deviations, gaps, or blockers.
Reference evidence the coordinator can inspect, and distinguish what you
observed from what you infer.

Finally, show the report and ask the user for authorization to send it to the
Coordinator address above. Approval to launch this task does not approve the
return message. If declined, or if messaging or the address is unavailable,
leave the report copyable for manual return.
```

In Codex prompts, name `send_message_to_thread` with the Coordinator `threadId` and `hostId`, omitting model and effort overrides. If the coordinator's address is unresolved, name a manual return destination.

- State each requirement once and leave routine implementation choices to the executor.
- Write a goal the user can understand without opening the plan: what a user can do, what behavior will hold, or what uncertainty will be resolved. A task label, file list, or "execute slices 2–3" is not a goal.
- `Done when` proves the goal within the authorized boundary. A diagnosis goal needs a reproduced failure, evidence for the cause, and a bounded repair recommendation; a local packet cannot claim a production outcome.
- For `ae-plan` and `ae-explore`, name the question, artifact path, and decision boundary instead of slices. For `ae-debug`, say whether to diagnose only or also fix. For `ae-work`, point to the plan's Architecture section instead of copying it, and keep the Delivery Map out of the prompt.

## Preview and ask

Resolve the host's project and destination settings first. This preparation is read-only. Preview:

- packet ID, the reuse-or-fresh choice and reason, and the existing chat title and reference or proposed new title;
- host, saved project, and actual local checkout path;
- environment: that checkout or an isolated worktree, with the reason;
- starting code: default branch, an exact existing ref, or a copy of the local working tree with uncommitted changes, identifying the inspected revision and relevant local changes;
- model, effort, relative cost, and why they fit, justifying any premium over a cheaper alternative.

Prefer a worktree for Git implementation work and the local checkout for a non-Git project. Every referenced input must exist in the starting state, so propose the local working tree explicitly when the packet needs uncommitted plans or code. For reuse, preview the existing checkout, code state, and fixed settings, and confirm the chat has no conflicting active work.

Then ask: “Create a new chat for packet <ID> with these settings and this prompt?” or “Send this follow-up for packet <ID> to <existing chat title>?” Explain that this skill requires approval of each preview. The user may approve, request changes, launch manually, or defer; do not re-ask about a deferred packet until new input reopens it. A batch approval must list its packet IDs.

## Dispatch after approval

Recheck availability, source state, and write-scope compatibility, then call the tool once with exactly the approved values.

In Codex, verify the current schema of these tools before calling:

- **New chat:** `list_projects` and `create_thread`. Use `environment.type=local` for the direct checkout or `worktree` for isolation. Omit `startingState` for the default branch, or use `working-tree` for the local copy and `branch` for an exact ref. Pass the approved model and effort explicitly.
- **Follow-up:** `send_message_to_thread` with the executor's `threadId` and `hostId`, omitting model and effort overrides.

Record success as `issued` with both addresses, and return the chat link, packet ID, addresses, and expected report. A failure or uncertain response does not prove that nothing was created: inspect host state before retrying. If the tools or settings are unavailable, keep the prompt available for manual launch.
