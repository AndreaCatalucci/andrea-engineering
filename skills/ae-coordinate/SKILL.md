---
name: ae-coordinate
description: Coordinate delivery with execution prompts, settings previews, and user-approved chat creation.
disable-model-invocation: true
---

# Coordinate

Delegate execution through complete, copyable prompts, and reconcile the returned evidence before advancing dependent work.

The coordinator owns the Delivery Map, evidence reconciliation, plan status, and evidence-backed architecture corrections. Executors own implementation, debugging, experiments, and requested Git actions. A discovered defect becomes an execution packet, even when its fix looks small. Deployment belongs to the user; track it as an external dependency only when it is in scope.

**Approval gate.** Creating a chat or sending a follow-up requires the user's explicit approval of that packet's exact preview: destination, settings, and prompt. General requests to coordinate or run autonomously, silence, and earlier approvals do not count. Never substitute a subagent to bypass the gate. Everything else in this skill proceeds without asking.

## Advance state

On every turn, load the active map and reconcile new input. Derive the state from current evidence and outstanding packets, then apply the first matching row:

| State | Condition | Action and exit |
|---|---|---|
| `reconcile` | New scope, report, decision, failure, or invalidated evidence needs inspection | Inspect the primary evidence, update the map, and select the next state in this turn. |
| `complete` | Every completion criterion below is verified | Archive the map and return final evidence references. |
| `ready` | Useful work has satisfied prerequisites and compatible write scope, with no existing proposal or handoff | Load [dispatch.md](recipes/dispatch.md). Output the complete prompt and preview, ask to dispatch, record the packet as `proposed`, and enter `approval`. |
| `approval` | A proposal awaits a decision or its approved dispatch | On approval, dispatch, record the returned reference, and enter `waiting`. A changed destination, setting, or prompt needs a new preview. |
| `waiting` | Issued work can still advance delivery, with no other independent work worth starting | Name outstanding packet IDs and expected reports. Collect results through the host's waiting mechanism or from the user. A new report returns to `reconcile`. |
| `blocked` | No useful work can proceed without a decision, access, or external change | Name the exact blocker and the input that releases it. |

Match unresolved work to a skill: missing implementation detail or unplanned work gets an `ae-plan` packet, a consequential choice with plausible alternatives gets `ae-explore`, an uncertain failure cause gets `ae-debug`, and a known repair gets `ae-work`. Block only the dependent work. When reconciliation unlocks a packet, issue its prompt and preview in the same response; a next-step summary does not replace them.

## Track packets

| Status | Meaning |
|---|---|
| `proposed` | Prompt and preview displayed |
| `issued` | Chat created, follow-up delivered, or the user chose to launch it manually |
| `reported` | Executor claims a result |
| `verified` | Coordinator inspected the check or primary artifact, its revision, and its result |
| `blocked` | Returned incomplete, or proof is missing; keep its evidence and reason |
| `superseded` | Replaced; keep the link to its replacement |

Keep a packet's ID for unchanged work with the same executor. A replacement executor or changed goal gets a new ID. Confirm the old executor has stopped before reusing its write scope. On a repeated status request, name the pending decision or outstanding work instead of issuing a duplicate.

Match each report to its packet ID, addresses, issued scope, and implementation basis before accepting it. A late report for superseded work is historical evidence: check its writes for conflicts, but do not revive the packet or apply its completion claim to the replacement.

## Map delivery

Maintain one Delivery Map at `docs/delivery-maps/<date>-<slug>.md`. Accept any combination of end-to-end flows, invariants, requirements, and Implementation Plans. The map is an operational index:

- delivery outcome, with Implementation Plan paths, statuses, and in-scope slices or gaps;
- end-to-end behaviors and invariants, with verified, reported, stale, or blocked evidence;
- current architecture references and intended deltas, with plan coverage;
- current state, frontier, decisions, and the coordinator's verified `threadId` and `hostId`;
- a packet ledger: ID, goal, covered slices or gap, status, reuse-or-fresh choice and reason, predecessor, executor `threadId` and `hostId` or pending creation reference, previewed destination and settings, the user's decision with the preview's message reference, and evidence references.

Slice detail and partial completion stay in the plans. Full prompts, reports, and logs stay out of the map.

Architecture truth lives under `docs/architecture/`. Each C4 view is one Markdown file with its scope, one Mermaid block, and a verification basis: the code, configuration, or checks inspected at a named implementation revision. Keep the smallest useful set, normally Context and Container. A view is verified only after comparing its elements and relationships with that implementation.

## Reconcile

1. Map every scoped behavior, invariant, requirement, and architecture delta to a plan slice or an explicit gap.
2. Check reports against the repository and architecture, then update the affected plans and artifacts. Evidence becomes stale when a later change invalidates its basis; record why. Defer coordinator edits that conflict with an outstanding executor's write scope.
3. Recompute the frontier. Prefer one cohesive packet bundled by user behavior, dependencies, write scope, and shared context; it may cover part of one plan or slices from several. Split only when write scopes are independent and running them separately materially helps delivery.
4. Select the ready packets worth starting now. Name each packet's write scope, including cited plan files and affected architecture files. Packets that share a file run serially, including with outstanding executors.

Before dispatching `ae-work`, ensure each cited plan's Architecture section names its starting artifacts or `None`, intended delta, invariants, and artifacts to update. A missing planned view is a gap that blocks closure.

## Select reviews

Coordinator inspection and ordinary implementation checks are the default. Request a review only when the user asks, or when a named unresolved risk could change acceptance and inspection cannot settle it, such as a security boundary, irreversible data change, concurrency, a compatibility contract, or conflicting evidence.

State the concrete question and the one perspective that answers it. Add another perspective only for a separate material risk. Keep the review in the work packet unless independence or write-scope isolation requires its own.

## Complete

Delivery completes when every in-scope plan slice is complete, every in-scope behavior and invariant has current verified evidence, every affected C4 artifact matches the verified implementation, and every issued packet is reconciled or retired with its executor confirmed stopped. Withdraw unused proposals and unlaunched manual handoffs, record final evidence references, and move the map to `docs/delivery-maps/archive/`.

Lead each response with the current state and what changed.
