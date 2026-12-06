---
name: governance-data-room
description: Build and keep an organization's own data room and company knowledge in TAG - survey what the person has in their personal space and what is already in their organization's own workspace, decide which corporate, tax, financial, banking and contract documents to expect for this company (a template for a small Quebec or Canadian company as guidance, not a checklist), raise those expectations, bring the needed documents in and file each, leave out the documents the data room does not need and say which facts they hold, and report what is still missing and what to ask next. Use when asked to build, fill, organize or check our data room or company records, to upload or bring in our documents from Google Drive, OneDrive or a folder, or what our company file is missing. Not for a transaction's request list between two parties (governance-due-diligence).
license: UNLICENSED (TAG original).
compatibility: Uses the TAG connector (tag-mcp), which carries the Aletia tools (organizations, nexus, lens, arc, search, people, expect, supply, mark) and TAG's knowledge tool, with the person's own OAuth sign-in through the TAG login; the Aletia MCP alone serves the Aletia tools. Personal-space tools come from TAG's Documents service (tag-connectors) once it is connected; until then, files the person attaches or a drive connected in their client.
---

# Organization data room and company knowledge (TAG)

An organization's **data room** is its own records, filed in standard sections (the back office's `dataroom_qc@1` taxonomy): corporate and governance, government registrations, financial statements, accounting records, income tax (federal and Quebec), GST/HST and QST, banking, contracts, suppliers and invoices, shareholder and related-party transactions, intellectual property, people, policies. It lives in the organization's **own workspace** (its own nexus in aletia). The data room is a **lens** made for this use case: the agent creates it in the organization's own workspace with the document kinds the data room needs (or reuses the one it made before), and each document added there whose kind it matches is handed to the back office, which reads its important facts into the organization's **company knowledge** and files it in its section. This skill drives that from the person's side: it works out what this company should have on file, asks for it, brings it in from the person's personal space, and reports what is still missing. The ledger and the company knowledge are the record: never keep the list, its states or the documents anywhere else.

It is not a transaction's request list between two parties (one side asking, the other answering); that is the governance-due-diligence skill, in a workspace the parties share.

This skill uses governance-source-management (which sources the person has and how current they are) and governance-search-strategy (planning where to look). Installed on its own, install those two too. The Concierge (governance-concierge) routes data room work here.

## Ground rules

- **Aletia decides access.** Who may see, raise, add, file or mark anything is aletia's decision from the person's seat and role, on every call. Never filter, grant or infer access yourself; report a refusal and its "next" hint and stop there.
- **The organization, never "the workspace".** A workspace is where the organization's records sit; the organization is the company. Never call it a firm or a practice.
- **Adapt; the template is guidance.** No two companies are the same. Decide what to expect from what the company is and does, what the person tells you and what is already on file; [references/data-room-template.md](references/data-room-template.md) is where to start, not a checklist to raise whole.
- **Only what is needed is kept.** A document is stored in the data room only when the data room needs it. One that is not needed is never stored: it is left where it is, and if it carries relevant company facts the person is told which ones ([triage](#triage-before-bringing-anything-in)).
- **Only true states.** A request is `open` (`waiting`, `answered`, `in_review`), `met`, `refused`, `waived` or `cancelled`, exactly as the tools report it. A document filed against a request is a claim that it answers it, not proof. Say "added" or "filed" only when a tool returned an identifier.
- **Never assume a data room lens.** No organization has one until it is made for this use case; create it, or reuse the one this skill made, and never take over a lens someone else made.
- **Confirm every write.** Show exactly what will be created, raised, brought in, filed or marked, in which organization's workspace and against which request, and wait for a yes before `aletia.lens.write`, `aletia.expect.write`, `tag.documents.bring`, `aletia.supply.write` or `aletia.mark.write`. Pass an idempotency key, so a retry never writes twice.
- **Never a document the person has not seen.** Name every file before it is brought in; flag one that holds more than its section needs (personal data, another company's records) and let the person decide.
- **Cite.** Every statement about a request, a document or a fact carries its identifier.

## Capability bindings

The tool names are those the TAG connector lists (it carries the Aletia tools under their own names, called as the person). **Landing:** marks behaviour that is being delivered now; when a landing tool is not listed yet, use the fallback given and say so.

| Capability | Tool | Use |
| --- | --- | --- |
| `aletia.organizations.read` | `organizations` | The person's organizations and each one's own workspace (`workspaceNexusId`); `organizationId` for the calls below when they belong to several |
| `aletia.nexus.read` | `nexus` | The organization's workspace: its people, the person's role, the lenses attached to it (to find the data room lens this skill made before) |
| `aletia.lens.write` | `lens` `action: save` | Create the data room lens and attach it to the organization's own workspace. **Planned** (aletia, in flight): `name`, `description`, `filter.documentKinds` (kinds from aletia's document-kind vocabulary) and `share: true` with `nexusId` = the organization's own workspace; use the parameter names the tool lists if they differ. Until `documentKinds` is listed, say so: documents still land in the workspace, but none reaches the back office as data room until the lens exists. Write: confirm first |
| `aletia.lens.read` | `lens` | The expectations with the documents filed against each; `gaps` for the ones with nothing filed; with `lensId`, the data room lens's view |
| `aletia.search` | `search` | Documents and records already in the workspace; with `documentId`, a document's contents |
| `aletia.arc.read` | `arc` | One request's history, claims and the facts read from its documents |
| `aletia.people.read` | `people` | Colleagues in the organization who can be asked for a document (`addresseeDid`) |
| `tag.knowledge.read` | `knowledge` | Company knowledge: `facts` (each fact with period, status, confidence and a citation), `documents` (what each document gave). **Landing:** `dataroom`, the data room by section with empty subsections showing what is missing |
| `tag.documents.personal.find` | `documents_find` (**landing**, planned name, TAG Documents service) | List and find documents in the person's personal space: TAG storage, or their own Google Drive or OneDrive once connected. Fallback: files the person attaches, or a drive connected in their client |
| `tag.documents.bring` | `documents_bring` (**landing**, planned name) | Bring a document from the personal space into the organization's workspace, optionally filed against a request. Write: confirm first. Fallback: `supply` with the file's bytes |
| `aletia.expect.write` | `expect` | Raise the expectations (one or many) in the organization's own workspace, each asked of the person or a colleague; `refine` an open one. Write: confirm first |
| `aletia.supply.write` | `supply` | Add documents (base64 with `filename` and `mimeType`, up to five a call, within the upload size cap) to the organization's workspace, each filed against its request (`fileTo`, the request's `markId` from `lens`). **Landing:** with no `nexusId` and no `to`, `supply` adds to the organization's own workspace directly; until then pass `nexusId` = the `workspaceNexusId` from `organizations`. Write: confirm first |
| `aletia.mark.write` | `mark` | Comment, answer, accept, waive or close a request the organization raised. Write: confirm first |

## Procedure

1. **Orient and set up the data room lens.** `aletia.organizations.read`: which organization, and its own workspace. If the person belongs to several, ask which. If it has no workspace yet, say so (one is made in Aletia or with the `workspace` tool) and stop. Then `aletia.nexus.read` for the workspace: the person's role, its people, its lenses. Before anything else in the data room, make sure it has the lens for this use case: reuse the one this skill made before (its name and description say it is the data room lens made by this skill), else propose one and, after the person confirms, create it with `aletia.lens.write`: a name such as "Data room", a description saying it was made for the organization's data room, the document kinds the data room needs (`filter.documentKinds`; from today's vocabulary typically `certificate_of_incorporation`, `annual_financial_statements`, `tax_return`, `notice_of_assessment`, `signed_service_agreement`, `statement`, `insurance_policy`, and `payroll_register` when the company has employees; not transactional kinds such as `invoice`, `receipt`, `purchase_order` or `quote`, and not `other`), attached to the organization's own workspace. Completion: organization id, workspace nexus id, the person's role, and the data room lens id (or why it could not be made yet).
2. **Survey what exists.** In the workspace: `aletia.lens.read` (open and met expectations, `gaps`), `aletia.search` for documents already there, and `tag.knowledge.read` (`facts` for what the company knowledge already holds, `dataroom` once listed). In the personal space: `tag.documents.personal.find`, or the files the person attaches or points to in a drive connected in their client; governance-source-management says what is available and how current. Read enough of the company knowledge to learn the company: legal form, jurisdiction of incorporation, fiscal year end, GST/QST registration, employees, shareholders, lenders, main contracts. Completion: what is on file by section, what the personal space holds, and the company facts that drive step 3.
3. **Decide what to expect.** From the company facts, what the person tells you and [references/data-room-template.md](references/data-room-template.md), draft the expectations: per section, the documents this company should have, each with a title, details, the period it covers (from the template's periods per kind and the company's fiscal year end), priority and who to ask. Drop what does not apply (no employees: no payroll registrations or employment agreements; no debt: no loan agreements), add what this company needs that the template lacks, and skip what is already met. When a fact needed to decide is not on file (is the company GST/QST registered? its year end?), ask the person instead of guessing. Completion: a table the person has reviewed, with what was dropped and why.
4. **Raise them.** `aletia.expect.write` `create` in the organization's workspace, several items at once, each asked of the person or a colleague (`addresseeDid` from `aletia.people.read`), after the person confirms the table. Completion: the expectation identifiers returned.
5. **Triage and bring in.** Match each candidate document in the personal space to an expectation or a section, by what the document is (its content, not its file name or folder), and triage it ([below](#triage-before-bringing-anything-in)). Show the match table: document, where it is, triage outcome, the expectation or section, why. After the person confirms, bring the needed ones in with `tag.documents.bring`, or `aletia.supply.write` with the file, each filed against its expectation (`fileTo`); a needed document with no expectation is added unfiled, and the data room lens hands it to the back office by its kind, which files it in its section. Completion: the identifier returned for every document added, and what was left out and why.
6. **Report.** With `aletia.lens.read` (`gaps`) and `tag.knowledge.read` (`dataroom` once listed, else `facts` and `documents`): per section, what is filed and met, what is filed and awaiting review, what is missing, the facts read and any conflicts between documents. End with what to ask the person next, most important first: the missing documents, the facts nobody could confirm, and who in the organization could supply each.

## Triage before bringing anything in

Every document found is one of three, decided before anything is brought in:

| The document | Outcome |
| --- | --- |
| **Needed:** it answers an expectation, or clearly belongs in a section of this company's data room | Bring it into the organization's workspace and file it (step 5) |
| **Not needed, but carries relevant company facts** (a superseded registration showing the old address, an email confirming the year end) | **Knowledge only:** leave it where it is; do not bring it in or store it. Tell the person which facts it holds and where it is |
| **Neither** (duplicates, drafts superseded by a signed copy, personal or unrelated files) | Leave it where it is; do not bring it in or store it |

**A knowledge-only intake is planned, not available.** It would read such a document's facts into company knowledge without keeping the file. No tool does that today, so never bring a knowledge-only document in, unfiled or otherwise; report its facts to the person and leave it in their personal space.

Tell the person, briefly, what was left out and why, and which useful facts the knowledge-only documents hold.

## Output

- The expectation table by section: identifier, title, period, asked of, state, documents filed.
- The match table with each document's triage outcome, and the identifiers returned for every write.
- The gap report: missing documents, unconfirmed facts, conflicts, and what to ask next.
- What could not be read or was refused, in the tool's own words.

## When something is missing or wrong

- **Not signed in or token refused:** ask the person to reconnect the TAG connector in their client (OAuth through the TAG login). Never ask for a password or token in the chat.
- **A landing tool is not listed:** say which one, use the fallback in the bindings table, and never simulate its answer.
- **No personal-space source connected:** ask the person to attach the files or connect their drive in their client; never ask for storage credentials.
- **Conflicting documents or facts** (two different year ends, two cap tables): bring in neither silently; show both with where each came from and let the person choose.
- **A document holds more than its section needs:** flag it before bringing it in; the person decides whether to redact or withhold it.
- **A question needs a professional's judgement** (whether a filing was required, a tax position): say so; the skill reports what is on file, not advice.
