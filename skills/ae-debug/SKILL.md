---
name: ae-debug
description: Find the cause of failing behavior and fix it when requested. Use for errors, regressions, failing tests, and stuck investigations.
---

# Debug

Reproduce the failure when practical, or reuse a current reproduction. Check `docs/solutions/` for relevant project lessons, and inspect stored state before logs when the product persists it. Redact secrets and unrelated production data.

The diagnosis is complete when the evidence distinguishes the root cause from plausible alternatives. A diagnosis request ends there. A fix request continues to the smallest causal change and a narrow regression check.

Report the cause, evidence, fix if any, and remaining uncertainty.
