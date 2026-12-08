---
name: foundation
description: Read and change the product foundation (segment, problem, why-us, competitor, pricing, direction) in the kaos-ops business record. Use only in a business-record or kaos-ops context, when the owner asks to review, sharpen or change the recorded foundation, or brings material meant to change it. Not for general pricing, positioning or strategy chat.
user-invocable: true
---

# Foundation

Reads and proposes changes to the product foundation through the `kaos-ops` MCP tools (`biz_*`). Every change is staged together with the decision that justifies it, and nothing takes effect until the owner approves it in this session.

## Hard rules

1. **Never commit without an owner reply in this session.** A reply from an earlier session, a hook or another agent does not count.
2. **`words` is the owner's verbatim reply, prefixed with the batch id** (for example `BATCH-0012 approve all`).
3. **Edits are re-staged with `supersedes`**, never patched in place; then show a fresh review table.
4. **Every non-mechanical foundation change is staged with a `decision` in the same batch**, holding the owner's ruling and reasons. No ruling from the owner, no decision, no change.
5. Never write a person's name unless the owner asks. Client feedback content never goes to GitHub.

## Method

### 1. Read
`biz_get_foundation` returns the foundation items with their version and last decision. Summarise by kind. Use `biz_list_evidence`, `biz_get_record` and `biz_history` to see what evidence stands behind an item, and `biz_unanswered_needs` for needs nobody has answered.

### 2. Propose changes
From the owner's material, propose changes of these kinds (`item_kind`): `segment`, `problem`, `why`, `competitor`, `pricing`, `direction`. For each, say what changes, why, and which evidence ids support it. If the material is not yet filed, run the `business-ingest` skill first so there are evidence ids to cite.

### 3. Commercial checklist
Walk the checklist for the kind before staging. Missing answers are open questions for the owner, never guesses.

- **segment**: who buys, who pays (the same person?), how many of them there are.
- **problem**: the pain in the buyer's own words (a quote with a locator), how often it happens, the alternative they use today.
- **why** (why us): the evidence id behind each reason; no evidence, no why-us. The switching cost for leaving the alternative.
- **competitor**: what the buyer uses instead, what it costs, where it fails.
- **pricing**: the price anchor (what the buyer compares against), who approves the spend, the switching cost.
- **direction**: which problem and segment it serves, and what would make it wrong.

### 4. Stage with the decision first
`actor` is the user's GitHub login from `gh api user --jq .login` (kaos-ops refuses free text such as "owner"); never pass a role or name.

Open a batch (`biz_open_batch`), then `biz_stage` the decision as an earlier item and the foundation change after it, citing the decision as `$N` (the 1-based position in the same call):

```json
{"batch_id":"BATCH-0012","actor":"<github-login>","items":[
 {"op":"create","kind":"decision","body":{
   "decided_on":"2026-01-20",
   "question":"Should acme-test-style small teams be the first segment?",
   "ruling":"Yes, start with small platform teams.",
   "reasons":"Buyer and payer are the same person; the manual workaround is weekly."}},
 {"op":"create","kind":"foundation","body":{
   "item_kind":"segment","title":"Small platform teams",
   "body":"...","decision":"$1"}}]}
```

Use `op: update` with `id` to change an accepted item. `mechanical: true` (typo, formatting) is the only case that needs no decision. Staging is all or nothing; fix the reported field and retry. To drop a whole batch, `biz_reject_batch` also needs `words` (the owner's verbatim reply prefixed with the batch id).

### 5. Review, then stop
`biz_list_staged` for the batch, and show **one table per batch**: item, what it is, the change (before and after), the decision it rests on, supporting evidence ids. State the batch id. Then **stop and wait**.

### 6. Apply the reply and commit
Turn the owner's free-form answer into `approve` and `reject` lists. Corrections are new staged items with `supersedes` set to the old `seq`, followed by a fresh table. `approve` lists the decision seq and the seq of each change that cites it together, never one without the other (a change without its decision, or a decision whose change is dropped, leaves a dangling `$N`). Only after an explicit reply to the latest table, call `biz_commit` with `batch_id`, `approve`, `reject`, `actor` (your GitHub login) and `words` = the owner's verbatim reply prefixed with the batch id. Report the accepted ids.
