# When to ask the user

Keep a decision with the people who have the evidence or authority to make it.

| Situation | Leader action |
| --- | --- |
| Two equivalent internal implementations | Ask the owner for the trade-off and choose the one that fits the project. |
| The issue omits an edge case covered by a documented contract | Apply the contract and cite it to the affected members. |
| The issue and product documentation conflict on an observable behavior | Ask the user to choose. State who is affected and recommend a default. |
| An action needs permission | Use the host's approval path. Keep the task assigned to the team. |

For example, an issue asks for a date filter on exports. Existing reports use
the account time zone, while the export API accepts UTC timestamps. If no
contract settles the question, ask the user which time zone defines a day.
Continue investigating the query and preparing fixtures in the meantime.

When the user answers, send the decision to the developer and verifier.
A choice for this export applies to this request. Ask before generalizing it
to all reports.
