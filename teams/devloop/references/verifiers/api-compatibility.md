# Existing API clients

Use when a change adds an optional parameter or changes a response consumed
by existing clients.

1. Capture a request from a supported client that omits the new parameter.
   Use a deterministic fixture and record the base revision.
2. Run that request against the base and the proposed revision. Compare
   status, field presence, types, ordering and documented defaults.
3. Exercise the new option with data on both sides of its boundary. For a
   date filter, include records immediately before and at local midnight.

Pass when the old client retains the documented behavior and the new request
selects the expected records. Report a failure with the smallest input and
observed difference. If either run is unavailable, report which comparison
remains unverified. Include both revision identifiers and redact credentials.
