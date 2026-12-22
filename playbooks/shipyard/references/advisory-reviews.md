# Reconcile advisory reviews on reentry

The Board retains evidence across activations. Pending notifications and
approvals expire. Never repost a delivery request or MR notice to restart work.

1. Find the latest Leader review checkpoint in progress posts. Check unresolved
   MR post IDs and newer `operations.mr_created` and `reviews.reported` posts.
   Without a checkpoint, page back by topic. Use previews and targeted searches
   by post ID, URL or head to locate originals. Keep the latest MR per URL.
   One task can span repositories.
2. Match reports by MR URL and exact head. Check the source post ID, task and
   base against the original. For older reports, verify differences such as a
   PR suffix on the task or a base SHA in place of a branch using delivery
   evidence. Leave ambiguous matches pending. Reuse matching outcomes, even
   skips and incomplete reports predating a repeated notice. Apply late reports
   only to their revision. Surface each decision, finding and gap once.
   Required reviews still apply.
3. For a missing outcome, confirm the MR is open and the base and head are
   current. Set aside closed, superseded or cancelled work. Follow active
   assignments, queued notices or live runs. Verify that any prior assignment
   is still active. If review still applies and has no owner, recheck for
   late reports and directly assign one reviewer the original MR post ID and
   exact scope. Request a [Board report](../roles/reviewer/tools/report-review.md)
   only. Recovery grants no authority for external publication or delivery.
4. When state changes, record a review checkpoint in Leader progress with the
   last checked post ID per topic, unresolved MR post IDs and new decisions
   with reasons and evidence IDs. An assignment stays pending until resolved.
   Keep delivery and unrelated work moving.
