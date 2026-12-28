# Code perspectives

A request for a thorough review matches every row whose trigger is present in the target or requested change.

| Perspective | Trigger |
|---|---|
| correctness | behavior-changing code, a bug fix, or an open-ended code review |
| simplicity | a refactor, new abstraction, duplicated mechanism, or architecture change |
| security | auth, secrets, untrusted input, permissions or consent, sensitive data, cryptography, or a moved trust boundary |
| tests | changed test files, or a changed contract whose coverage is in question |
| concurrency | shared mutable state, locks, async races, or cancellation |

Requirements specific to a perspective:

- **correctness:** tie each regression gap to a named faulty implementation.
- **simplicity:** read the immediate callers and existing code that already does this job. When a new pattern duplicates an existing one, cite the existing one. Two equally clear versions are not a finding.
- **security:** follow sensitive data through processing, storage, sync, and deletion, including whether the required permission or consent exists. Name the violated contract and the conditions that reach it.
- **tests:** read the coverage for each changed contract, including unchanged tests. Name a plausible faulty implementation and check whether the tests would reject it. Report tests that accept it or pass for the wrong reason, with the smallest test that would reject it.
