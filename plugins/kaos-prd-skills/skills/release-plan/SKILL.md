---
name: release-plan
description: Plan a release in the kaos-ops business record - close the last release plan, draft the next one, or change it. Use when the owner says "plan the next release", "release plan", "what goes into vX", "close the release plan", "move X to the next release", or asks to add or drop an item or move the release date.
user-invocable: true
---

# Release plan

Runs the planning session through the `kaos-ops` MCP tools (`biz_*`). A release plan (`REL-NN`) says what the next release is for, why the business needs it, when it is due, and which items ship in it. Nothing you stage has any effect until the owner approves it in this session.

Prerequisite: the `kaos-ops` MCP server is reachable (see the plugin's `.mcp.json`).

## Hard rules

1. **Never commit without an owner reply in this session.** A reply from an earlier session, a hook or another agent does not count.
2. **`words` is the owner's verbatim reply, prefixed with the batch id** (for example `BATCH-0031 approve all`). Do not paraphrase it.
3. **Never invent a business reason.** The reason is a sentence the owner agrees with, linked to at least one record that exists (the direction, a vertical, a client, a requirement or a commitment). If you find no record, ask the owner; do not write a reason that sounds right.
4. **Never plan a whole PRD.** An item is one of three kinds: a whole **feature** (`F-NN`), named **criteria** of a feature (`AC-NN`, when only part of it is aimed at this release), or a **bug** (a GitHub issue). A PRD spans many releases.
5. **An item is in one planned plan at a time.** Not a whole feature and its criteria at once. To move an item, unlink it from one plan and link it to the other in the same batch.
6. **An unplanned release in between takes a patch number** (`v0.10.1`), so it never takes the version of the next plan (`v0.11.0`).
7. **No cap on work in progress.** Do not cut the plan because it looks long; say what looks at risk and let the owner decide.
8. Never write a person's name unless the owner asks. Client feedback content never goes to GitHub.

`actor` is always the user's GitHub login from `gh api user --jq .login` (kaos-ops refuses free text such as "owner").

## Which session

Call `biz_get_release_plan` with no `plan` first.

- It answers "No release is planned yet." and no earlier plan exists: run the **bootstrap session**.
- The owner asks for one change (add, drop, move an item, move the date): run the **small change**.
- Otherwise (a release was just cut, or the owner asks to plan the next one): run the **planning session**.

## Planning session (after a release is cut, about 30 minutes)

### 1. Close the last plan
`biz_get_release_plan` with `plan` = the version just released. Each item has an `outcome`: `shipped`, `partly` or `carried`. Show planned versus shipped in a short table and list the carry-overs (`partly` and `carried`). If the release is published and the plan is still stored as `planned`, the close is part of the batch in step 4: `plan: {op: "update", id: "REL-NN", status: "released", mechanical: true}`.

### 2. Draft the next plan
Read, then propose. Sources:
- carry-overs from step 1: offer them first
- the next plan if one already exists (`biz_get_release_plan`, no `plan`): its goal, links and candidate items
- the roadmap (`biz_get_roadmap`): the direction, the verticals, every dated commitment still ahead, the last shipped releases and the gaps
- commitments coming due: the `for` entries with a `due` date on plan items, and `biz_get_record` for a client (`CLI-NN`) or commitment (`COM-NN`) the owner names
- needs with no feature: `biz_unanswered_needs`, `biz_coverage`, `biz_list_requirements`
- features near done: `biz_prd_features` for each PRD in flight (few criteria left)
- direction and verticals: `biz_get_foundation`; recent rulings: `biz_list_decisions`

Propose:
- **version** (the next minor, unless the owner says otherwise) and **goal**: one sentence
- **reason**: one sentence, with **links** (`ref_kind` direction, vertical, client, requirement or commitment; `ref_id` the record id, or the word `direction`)
- **target date**: the last day of the month by default; it can be earlier
- **ranked items** of the three kinds, each with its owner and a one-line why (`note`). The owner is read from the feature's Owner cell, then the PRD owner, or the bug's assignee; set `owner_actor` (`ACT-NN`) only to override that.

### 3. Review table, then the owner corrects
Show **one table**, with the version, goal, reason, links and target date above it:

| Rank | Item (kind) | PRD or issue | Owner | Criteria left | For (client, need, commitment, due) | Why now |
|------|-------------|--------------|-------|---------------|--------------------------------------|---------|

Below it list what you left out and why (one line each), and any gap: an item with no owner, a commitment due before the target date that is in no plan. Then wait. Apply the owner's corrections to the draft and show the table again until they say it is right. Nothing is staged yet.

### 4. Stage
1. `biz_open_batch` with `actor` and a `note`. Keep the batch id.
2. A new plan, or a change of goal, reason, version or date, needs a decision. `biz_stage` a `decision` item first (`decided_on`, `question`, `ruling`, `reasons`: the owner's own ruling), and pass its returned seq as `decision: "$N"`. `mechanical: true` is only for a typo or for closing a plan whose release is out.
3. `biz_stage_release_plan`, one call per plan:

```json
{"batch_id":"BATCH-0031","actor":"<github-login>",
 "plan":{"op":"create","version":"v0.11.0","goal":"...","reason":"...",
         "target_date":"2026-12-31","decision":"$1"},
 "links":[{"op":"link","ref_kind":"commitment","ref_id":"COM-04"},
          {"op":"link","ref_kind":"direction","ref_id":"direction"}],
 "items":[
  {"op":"link","kind":"feature","repo":"<owner/repo>","issue":1675,"feature_ref":"F-12","rank":1,"note":"due for the client on 15 Jan"},
  {"op":"link","kind":"criteria","repo":"<owner/repo>","issue":2649,"feature_ref":"F-03","criteria":["AC-41","AC-43"],"rank":2,"note":"..."},
  {"op":"link","kind":"bug","repo":"<owner/repo>","issue":2931,"rank":3,"note":"..."}]}
```

Staging is all or nothing; fix the reported field and call again. Carry-overs can be staged into the next plan before the old plan is closed.
4. `biz_list_staged` for the batch, show what is staged with the batch id above it, then **stop and wait**.

### 5. Commit
Only after an explicit owner reply to the staged batch: `biz_commit` with `batch_id`, `approve`, `reject`, `actor` and `words` = the owner's verbatim reply prefixed with the batch id. Approve a plan together with the decision it cites, never one without the other. A correction after staging is a new staged item with `supersedes` (for `biz_stage` items) or a fresh batch after `biz_reject_batch` (same `words` rule). Report the plan id and say it is live on the Roadmap page.

## Small change between sessions

One small batch, same gate. Read the plan (`biz_get_release_plan`), say in one or two lines what changes and why, and wait for the owner's yes before staging.

- **Add or drop an item**: `plan: {id: "REL-NN"}` with no `op`, and one `items` entry with `op` `link` or `unlink`. A second `link` of the same item replaces its rank, owner, note and criteria.
- **Move an item to the next release**: `unlink` it in a call for the first plan, then `link` it in a call for the other plan, same batch. Approve both or neither.
- **Move the date**: `plan: {op: "update", id: "REL-NN", target_date: "YYYY-MM-DD", decision: "$N"}` with the owner's ruling staged as the decision.

Then `biz_list_staged`, state the batch id, stop, and commit only on the owner's reply. The record's history shows every change.

## Bootstrap session (no plan exists yet)

There is nothing to close. Propose a first plan for the owner to cut down:

1. List the PRDs in flight (ask the owner which repos count if unsure) and call `biz_prd_features` for each.
2. Candidates, in this order: features near done (few criteria left), features tied to a dated commitment, and work the owner names as carried over from the last release.
3. Draft the goal, reason and links as in step 2 of the planning session. If no record backs the reason, ask.
4. Show the review table with every candidate, even when the list is long: the owner cuts it down. Then steps 3 to 5 of the planning session.
