---
description: Resolve design choices involving public contracts, ownership boundaries, migration or compatibility.
---

Trace a representative request through the current code. Identify who owns
the data and behavior that will change. Compare the smallest viable change
with the alternative that best addresses the main risk.

Recommend one approach. For a standalone design, report directly to the
Leader. For a shared design, use `submit-design` and return its post ID to
the Leader. Include affected interfaces, invariants, migration constraints
and a concrete failure the verifier can look for.
Route unresolved product decisions to the Leader with the consequences of
each choice.
