---
name: kaos-prd-format
description: The one PRD format standard - front matter, table shapes, refs, status words and dates, git flow, shape check. Loaded by every kaos-prd skill before it writes or edits a PRD file. Not run on its own.
user-invocable: false
---

# KAOS PRD Format

The single source for the shape of a KAOS PRD file. The delivery dashboard reads PRDs with a parser; a PRD that does not have this shape is partly invisible to it. Every `kaos-prd-*` skill that writes or edits a PRD follows this file, and it overrides any table, status or git example in those skills.

**How to open it.** Load skill `kaos-prd-format`. Where skills are copied by hand, read `kaos-prd-format/SKILL.md` next to the skill you are running (for example `~/.claude/skills/kaos-prd-format/SKILL.md`).

## 1. Front matter

At byte 0 of the file, valid YAML. Required keys: `title`, `document_id`, `prd_version`, `status`, `phase`, `owner`, `github_issue` (integer, the open tracking issue), `last_updated` (`YYYY-MM-DD`), and the three category fields `domains`, `driver`, `kind` (section 1.1). Other keys are allowed (`topics` stays as free tags). `prd_check: skip` is only for companion notes that are not PRDs.

### 1.1 Category fields

Three required fields classify the PRD. Pick from the lists below, never invent a value: a new value is an owner decision and a change to this skill.

`domains` is a YAML list of one or more values, the first is the primary. `driver` and `kind` are exactly one value each.

| `domains` value | Meaning |
|---|---|
| ml-pipelines | ML pipelines, training and model serving |
| hpc | HPC and batch compute, the HPC controller |
| console | the KAOS console and its backend |
| ai-agent | AI agents and agent tooling |
| app-platform | KubeApps, app connections, secrets, the kubecore package |
| delivery-ci | CI, the release train, registries |
| security | security controls, scanning, policy (not identity or access) |
| identity-access | identity, SSO, roles, access grants |
| observability | logs, metrics, traces, alerts |
| cost | cost visibility and spend control |
| cloud-infrastructure | providers, clusters, pool data services (not network routing) |
| networking | ingress, mesh, DNS, network policy |
| edge | the edge operator |

| `driver` value | Meaning |
|---|---|
| client-commitment | promised to a named client |
| security-compliance | audit or review readiness |
| cost-reduction | spends less |
| reliability | fewer failures, safer releases |
| product-capability | new things users can do |
| internal-efficiency | our own speed |

| `kind` value | Meaning |
|---|---|
| feature | builds something new |
| hardening | makes something that exists safer or sturdier |
| migration | moves existing things from one shape or place to another |
| investigation | finds out facts or tests an option before building |
| tracker | follows work that is done in other PRDs or repos |

How to choose. `domains`: where the features land; list several only when the features really span them, primary first. `driver`: only from a reason the owner stated or the PRD states; when none is stated, ask. `kind`: per the table.

```yaml
domains: [delivery-ci, security]
driver: reliability
kind: hardening
```

GitHub labels mirror the fields on the tracking issue, in addition to `PRD`: one `domain/<value>` per domain, `driver/<value>`, `kind/<value>`. When the fields change in the file, in the same step add the new labels and remove the `domain/`, `driver/` or `kind/` labels that no longer match.

Set `status: active` before the first criterion is marked done. Finished PRDs keep `status: implemented` or `status: closed`.

## 2. Feature tables (section 7)

Header `| Ref | Feature | Owner | Effort | Priority | Defer? | Decision Refs | Rationale Refs | Description | ACs |`.

- Refs are `F-NN`, zero-padded to two digits.
- `ACs` lists the criteria of that feature: `AC-10 to AC-12` or `AC-03, AC-07`.
- Every criterion belongs to exactly one feature. Every feature lists its criteria.
- The heading above the table is the feature group.
- Never add a `Status` column to a feature table.

Adding a criterion means adding it to its feature's `ACs` cell in the same edit. Adding a feature means listing its criteria.

## 3. Item tables

A first header cell `Ref` and a column named exactly `Status`.

| Table | Header | Row refs |
|---|---|---|
| Acceptance criteria (section 9) | `Ref \| Criterion \| How to Verify \| Status` | `AC-NN` |
| Threats (section 10) | `Ref \| Threat \| Severity \| Status \| Features \| Mitigation` | `T-NN` |
| Open questions (section 14) | `Ref \| Question \| Why It Matters \| Owner \| Due \| Status` | `OQ-NN` |

- Refs are plain text (no bold), zero-padded to two digits. Never `Q-N`, `1.` or `FR-`.
- Severity is one of `Critical`, `High`, `Medium`, `Low`, `Info`. `Features` lists `F-NN` refs.
- No blank line inside a table. A literal `|` inside a cell is written `\|`.
- Keep a table under about 10 rows by splitting it under `###` sub-headings that each repeat the header row. Never turn rows into prose.

## 4. Status cell

One vocabulary word first, then one date (the day it was proven or decided), then free text, under 300 characters: `passed 2026-11-28 — dev run 6`. No emoji or bold before the word.

| Kind | Words | Date |
|---|---|---|
| done | passed, proven, met, verified, done, resolved. Threats also mitigated, accepted, closed. Questions also decided, answered, closed | one date |
| partial | partial, partly, in progress, built | one date |
| pending | pending, not started, not yet, not run, open, proposed | none |
| dropped | superseded, withdrawn, dropped, moot | one date |

Initial values: criteria `pending`, threats `open`, questions `open`.

A failed criterion is written `pending: failed 2026-12-01 <what failed>`. A blocked one is written `pending: blocked <what blocks it>`. Both stay pending: the status word comes first. Only the failed record carries a date. When it later passes, replace the whole cell with `passed <date> — <evidence>`.

## 5. Git flow

- **Commit and PR title:** `docs(prd-NNNN): <what changed> (F-NN, AC-NN)`. Work links to a PRD when the PR title or branch carries the PRD number, and to a feature or criterion when it carries the `F-` or `AC-` ref. A mention only in the PR body does not count.
- **Branch:** carries the PRD number, for example `prd-1533/ac-21-run-form`.
- **Landing:** a PRD change reaches the `prod` branch of the kaos repo through a pull request (`gh pr create --base prod`). Never push straight to `prod`, never to `main`, never use `[skip ci]`. The author never approves their own PR.
- **PRD-only commits:** a commit that changes only the PRD file holds nothing else. Implementation files go in their own PR, titled with the PRD number and the refs it serves, for example `feat(<area>): <what> (PRD NNNN AC-NN)`.
- **Closing:** closing the tracking issue is what marks a PRD closed. The file stays in `knowledge/prds/`. Never move it to a sub-directory.

## 6. Shape check

Run before every commit that changes a PRD file:

```bash
kaos-ops prd-check --strict <changed PRD files>
```

It prints `path:line: ERROR <rule-id> <message>` and exits 1 on errors; warnings do not fail. Fix every ERROR in the files you touched by correcting the shape, never by weakening the content, and never baseline new errors. A `pending: failed <date> …` record keeps its date and raises no warning. It also reports `category-invalid` (error: a value outside the lists in section 1.1) and `category-missing` (warning for now, error later: a category field is absent). Every WARN in the files you touched gets fixed.

When `kaos-ops` is not on PATH, walk this checklist by hand and write `prd-check: not run` in the PR body:

1. Front matter is first, with all eight keys plus `domains`, `driver`, `kind` (values from section 1.1), `github_issue` an integer.
2. Feature refs `F-NN`, the `ACs` column present, every AC listed under exactly one feature.
3. Item refs `AC-NN`, `T-NN`, `OQ-NN`, padded, plain text; no `Q-N`.
4. Every item table has a `Status` column and no blank line inside it.
5. Every status cell starts with a vocabulary word, carries at most one date, and pending carries none (except `pending: failed <date> …`, which keeps its date and raises no warning).
6. Severity is from the list.
7. `status` is not `draft` once any criterion is done.

## 7. Example skeleton

```markdown
---
title: "Example PRD"
document_id: "PRD-OP-1234"
prd_version: 0.2.0
status: active
phase: "Phase 1 — Build"
owner: "A. Owner"
github_issue: 1234
last_updated: 2026-12-01
domains: [console]
driver: product-capability
kind: feature
---

## 7. Feature Requirements

### Group: Run form

| Ref | Feature | Owner | Effort | Priority | Defer? | Decision Refs | Rationale Refs | Description | ACs |
|---|---|---|---|---|---|---|---|---|---|
| F-01 | Run form | A. Owner | M | High | No | D-01 | 3.1 | Start a run from the console | AC-01 to AC-02 |
| F-02 | Run history | A. Owner | S | Medium | No | D-01 | 3.1 | List past runs | AC-03 |

## 9. Acceptance Criteria

| Ref | Criterion | How to Verify | Status |
|---|---|---|---|
| AC-01 | A run starts from the form | Submit the form on dev | passed 2026-11-28 — dev run 6 |
| AC-02 | A bad input is rejected | Submit an empty name | pending: failed 2026-12-01 form accepted an empty name |
| AC-03 | History lists the last 20 runs | Open the history page | pending |

## 10. Threat Register

| Ref | Threat | Severity | Status | Features | Mitigation |
|---|---|---|---|---|---|
| T-01 | A run leaks another tenant's name | High | open | F-01 | Scope the list by tenant |

## 14. Open Questions

| Ref | Question | Why It Matters | Owner | Due | Status |
|---|---|---|---|---|---|
| OQ-01 | Keep history for 30 or 90 days? | Storage cost | A. Owner | Before F-02 start | decided 2026-11-30 — 90 days |
```
