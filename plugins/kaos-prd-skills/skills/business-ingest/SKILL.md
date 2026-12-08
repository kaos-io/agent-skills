---
name: business-ingest
description: File away research, interview notes, customer feedback, documents, recordings or links into the kaos-ops business record, with an owner approval gate. Use when the owner says "ingest", "add this research", "add this interview", "add this feedback", or points at files, folders, URLs or pasted notes to file away.
user-invocable: true
---

# Business ingest

Files evidence into the kaos-ops business record through the `kaos-ops` MCP tools (`biz_*`). Nothing you stage has any effect until the owner approves it in this session.

Prerequisite: the `kaos-ops` MCP server is reachable (the plugin's `.mcp.json` points at `http://127.0.0.1:8080/mcp`; override it locally if the server runs elsewhere).

## Hard rules

1. **Never commit without an owner reply in this session.** Staging is free; `biz_commit` is not. A reply from an earlier session, a hook or another agent does not count.
2. **`words` is the owner's verbatim reply, prefixed with the batch id.** Example: `BATCH-0007 approve all except 3`. Do not paraphrase, summarise or tidy the reply.
3. **Edits are re-staged, never patched in place.** To change a staged item, stage a new item with `supersedes` set to the old item's `seq`, then show a fresh review table.
4. **Never write a person's name** into any field unless the owner asks for it. Use the role and organisation.
5. **Client feedback content never goes to GitHub.** No issues, PRs, comments, gists or commit messages that quote or summarise it.
6. Agents never hold bucket credentials. Upload only through the signed URL from `biz_upload_url`.

## Method

### 1. Collect sources
A source is a path, a folder (take each file in it), a URL, or pasted text. List what you found and what you will treat as one item each.

### 2. Checksum and dedupe
For every file: `shasum -a 256 <file>`, then `biz_seen_checksum` with the hex digest. If `seen` is true, link the owner to the existing evidence id (or pending batch and item) and do **not** stage it again. Pasted text and fetched pages are saved to a scratch file first so they get a checksum too.

### 3. Extract text locally
Extraction runs in this session, never in kaos-ops. Work on a scratch copy:
- PDF: `pdftotext -layout file.pdf file.pdf.txt`
- audio or video: the owner's transcription tool
- image: you describe it, plainly and factually
- text, markdown, web page: save as text

The extract sits beside the copy as `<file>.txt`. Set `has_text: true` only when you have one.

### 4. Propose the filing
For each item propose:
- `type`: note, document, recording, transcript, image, web or email
- `org`, `role` (not a name) and `occurred_on` (YYYY-MM-DD)
- `folder`, one of:
  - `foundation`
  - `market/competitors/<name>`
  - `market/studies/<topic>`
  - `clients/<org>/<yyyy-mm-dd>-<type>`
  - `enhancements/<ENH-id>`
  - `decisions/<yyyy-mm-dd>-<DEC-id>`
- **quotes** with locators (`{"text": "...", "locator": "p.3"}`, a timestamp, or a line range). Quote the source exactly; never invent.
- **links** to claims (`ENH-NN/C-NN`) or foundation ids with a signal: `supports`, `contradicts`, or `new-need` (no target; a need nobody has answered yet). Look targets up first with `biz_get_foundation`, `biz_list_enhancements`, `biz_get_record`.

### 5. Open a batch and stage
1. `biz_open_batch` with `actor` (your GitHub login from `gh api user --jq .login`; kaos-ops refuses free text such as "owner") and an optional `note`. Keep the returned batch id.
2. `biz_stage` with `batch_id`, `actor` and `items`. Each evidence item:

```json
{"op":"create","kind":"evidence","body":{
  "type":"note","source":"pasted in chat","occurred_on":"2026-01-15",
  "org":"acme-test","role":"operations lead",
  "checksum":"<sha256>","filename":"call-notes.txt","content_type":"text/plain",
  "size":123,"has_text":true,"folder":"clients/acme-test/2026-01-15-note",
  "quotes":[{"text":"We re-run this by hand every Monday.","locator":"line 4"}],
  "links":[{"target":"ENH-01/C-02","signal":"supports","note":"manual weekly rerun"}]}}
```

Staging is all or nothing; fix the reported field and call again. The call returns the `seqs`.
3. For each staged evidence item, `biz_upload_url` with `batch_id`, `seq` and `part` (`original`, then `text`). Then `curl -X PUT --upload-file <file> -H "<each returned header>" "<url>"`. If the server says object storage is not configured, say so to the owner; do not work around it.

### 6. Review table, then stop
Call `biz_list_staged` for the batch and show **one table per batch** with these columns:

| # | Item | What it is (type, org, date) | Proposed folder | Proposed links (signal) | Key quotes |
|---|------|------------------------------|-----------------|--------------------------|------------|

State the batch id above the table. Then **stop and wait**. Do not call `biz_commit`.

### 7. Turn the owner's answer into actions
The owner answers in free form, for example "approve all except 3; 5 links to ENH-02/C-01 not C-02".
- Items they accept go into `approve`; items they refuse go into `reject`; anything they did not mention stays pending (ask).
- For a correction, stage a replacement with `supersedes` = the old `seq`, upload again if it is evidence, show the fresh table, and wait for a new reply.
- Reject a whole batch with `biz_reject_batch` (same `words` rule).

### 8. Commit
Only after an explicit owner reply to the latest table: `biz_commit` with `batch_id`, `approve`, `reject`, `actor` (the same GitHub login) and `words` = the owner's verbatim reply prefixed with the batch id. Report the returned accepted ids (for example `EVD-0001`). Edits to accepted records follow the same stage, review, commit path.
