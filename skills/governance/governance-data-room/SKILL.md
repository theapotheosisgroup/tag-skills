---
name: governance-data-room
description: Build and keep an organization's own data room and company knowledge in TAG - survey what the person has in their personal space and what is already in their organization's own workspace, decide which corporate, tax, financial, banking and contract documents to expect for this company (a template for a small Quebec or Canadian company as guidance, not a checklist), raise those expectations, bring the needed documents in and file each, leave out the documents the data room does not need and say which facts they hold, and report what is still missing and what to ask next. Use when asked to build, fill, organize or check our data room or company records, to upload or bring in our documents from Google Drive, OneDrive or a folder, or what our company file is missing. Not for a transaction's request list between two parties (governance-due-diligence).
license: UNLICENSED (TAG original).
compatibility: Uses the TAG connector (tag-mcp), which carries the Aletia tools (organizations, nexus, lens, arc, search, people, expect, supply) and TAG's knowledge tool, with the person's own OAuth sign-in through the TAG login; the Aletia MCP alone serves the Aletia tools. Personal-space tools come from TAG's Documents service (tag-connectors) once it is connected; until then, files the person attaches or a drive connected in their client.
---

# Organization data room and company knowledge (TAG)

An organization's **data room** is its own records, filed in standard sections (the back office's `dataroom_qc@1` taxonomy): corporate and governance, government registrations, financial statements, accounting records, income tax (federal and Quebec), GST/HST and QST, banking, contracts, suppliers and invoices, shareholder and related-party transactions, intellectual property, people, policies. It lives in the organization's **own workspace** (its own nexus in aletia), as ordinary requests and filings. The data room is a **package** (a "Deliverable", like the back office's Books package): the **Data room** package (**landing**), whose client lens **Data room** selects the requests tagged `data-room`, with one folder per section, and whose request templates are one per document and period. The package is applied to the workspace the way every package is; this skill never makes its lens or templates by hand. Each document filed against a request that lens selects is handed to the back office through aletia's existing lens hand-off: the back office reads its important facts into the organization's **company knowledge** and files it in its section of the back office's **data room index**. This skill drives that from the person's side: it works out what this company should have on file, raises those requests from the package's templates (adapting them), brings the documents in from the person's personal space and files each against its request, and reports what is still missing. The ledger and the company knowledge are the record: never keep the list, its states or the documents anywhere else.

It is not a transaction's request list between two parties (one side asking, the other answering); that is the governance-due-diligence skill, in a workspace the parties share.

This skill uses governance-source-management (which sources the person has and how current they are) and governance-search-strategy (planning where to look). Installed on its own, install those two too. The Concierge (governance-concierge) routes data room work here.

## Ground rules

- **Aletia decides access.** Who may see, raise, add or file anything is aletia's decision from the person's seat and role, on every call. Never filter, grant or infer access yourself; report a refusal and its "next" hint and stop there.
- **The organization, never "the workspace".** A workspace is where the organization's records sit; the organization is the company. Never call it a firm or a practice.
- **Adapt; the template is guidance.** No two companies are the same. Decide what to expect from what the company is and does, what the person tells you and what is already on file; the package's templates and [references/data-room-template.md](references/data-room-template.md) are where to start, not a checklist to raise whole.
- **The package, never a hand-made lens.** The Data room lens and its templates come only from the Data room package, applied to the organization's own workspace the way packages are. Never create, save, change or attach a lens yourself, and never use another lens as the data room. If the package is not applied, say so and who in the organization could apply it.
- **Every document is filed against a request.** Only a document filed against a request the Data room lens selects reaches the back office. A needed document with no request gets one first (a one-off request tagged `data-room` and its section's tag), then is filed against it; never add a document unfiled.
- **Only what is needed is kept.** A document is stored in the data room only when the data room needs it. One that is not needed is never stored: it is left where it is, and if it carries relevant company facts the person is told which ones ([triage](#triage-before-bringing-anything-in)).
- **Only true states.** A request is `open` (`waiting`, `answered`, `in_review`), `met`, `refused`, `waived` or `cancelled`, exactly as the tools report it. A document filed against a request is a claim that it answers it, not proof. Say "added" or "filed" only when a tool returned an identifier.
- **Confirm every write.** Show exactly what will be raised, brought in or filed, in which organization's workspace and against which request, and wait for a yes before `aletia.expect.write`, `tag.documents.bring` or `aletia.supply.write`. Pass an idempotency key, so a retry never writes twice.
- **Never a document the person has not seen.** Name every file before it is brought in; flag one that holds more than its section needs (personal data, another company's records) and let the person decide.
- **Cite.** Every statement about a request, a document or a fact carries its identifier.

## Capability bindings

The tool names are those the TAG connector lists (it carries the Aletia tools under their own names and schemas, called as the person). **Landing:** marks behaviour that is being delivered now; when a landing tool or package is not there yet, use the fallback given and say so.

| Capability | Tool | Use |
| --- | --- | --- |
| `aletia.organizations.read` | `organizations` | The person's organizations and each one's own workspace (`workspaceNexusId`, null until made); `organizationId` for the calls below when they belong to several |
| `aletia.nexus.read` | `nexus` | With `nexusId` = the organization's own workspace: its people, the person's party and role, the lenses attached to it (the Data room lens, from the Data room package, **landing**) and its request templates (the package's, one per document and period; listed to the operator side only) |
| `aletia.lens.read` | `lens` | `nexusId` and `lensId` = the Data room lens: the data room's requests by section folder, with the documents filed against each (`detail: full` for each document's `recordId` and each request's tags); `filter: { gaps: true }` for open requests with nothing filed, `filter: { status: … }` by state. Each request's `markId` is the request id `fileTo` takes |
| `aletia.search` | `search` | Documents and records already in the workspace (text matches what the ledger records, never file contents); with `documentId`, a document's contents |
| `aletia.arc.read` | `arc` | One request's history, claims and the facts read from its documents |
| `aletia.people.read` | `people` | Colleagues in the organization who can be asked for a document (`addresseeDid`) |
| `tag.knowledge.read` | `knowledge` | Company knowledge: `facts` (each fact with period, status, confidence and a citation), `documents` (what each document gave). **Landing:** `dataroom`, the back office's data room index: documents by section, with empty subsections showing what is missing |
| `tag.documents.personal.find` | `documents_find` (**landing**, planned name, TAG Documents service) | List and find documents in the person's personal space: TAG storage, or their own Google Drive or OneDrive once connected. Fallback: files the person attaches, or a drive connected in their client |
| `tag.documents.bring` | `documents_bring` (**landing**, planned name) | Bring a document from the personal space into the organization's workspace, filed against its request. Write: confirm first. Fallback: `supply` with the file's bytes |
| `aletia.expect.write` | `expect` | In the organization's own workspace (`nexusId`): `action: apply_template` with a `templateId` from `nexus` raises one request from a package template (optional `dueDate`; the operator side only); `action: create` raises one-off requests (up to 20 a call: `label`, `description`, `priority`, `tags` with `data-room` and the section's tag, `requiredFacts`, `addresseeDid` to ask a colleague); `action: refine` changes an open request's label, description, tags, facts or questions (raiser only). Every call takes an `idempotencyKey`. Write: confirm first |
| `aletia.supply.write` | `supply` | Add documents to the organization's own workspace: `nexusId` = its `workspaceNexusId`, `documents` (up to five a call, within the upload size cap), each a new file (`filename`, `contentBase64`, `mimeType`) or one already in the workspace (`recordId`), each with its `fileTo` (the request it answers), and an `idempotencyKey`. Write: confirm first |

## Procedure

1. **Orient.** `aletia.organizations.read`: which organization, and its own workspace. If the person belongs to several, ask which. If it has no workspace yet, say so (aletia makes it when the organization is registered, or the first time it is needed) and stop. Then `aletia.nexus.read` for the workspace: the person's role, its people, its lenses and its templates. Look for the **Data room** lens and the Data room package's templates attached there. If they are not there (the package is **landing**), say that the Data room package is not applied to this workspace, that it is applied the way the organization's packages (Deliverables) are, by someone aletia lets do so, and that until it is, filed documents do not reach company knowledge or the data room index; survey and draft (steps 2 and 3) but raise and file nothing, because a lens attached later does not hand off what was filed before it. Completion: organization id, workspace nexus id, the person's role, the Data room lens id and its template ids, or why they are missing.
2. **Survey what exists.** In the workspace: `aletia.lens.read` through the Data room lens (requests by section, met and open, `gaps`), `aletia.search` for documents already there, and `tag.knowledge.read` (`facts` for what the company knowledge already holds, `dataroom` once listed). In the personal space: `tag.documents.personal.find`, or the files the person attaches or points to in a drive connected in their client; governance-source-management says what is available and how current. Read enough of the company knowledge to learn the company: legal form, jurisdiction of incorporation, fiscal year end, GST/QST registration, employees, shareholders, lenders, main contracts. Completion: what is on file by section, what the personal space holds, and the company facts that drive step 3.
3. **Decide what to expect.** Start from the package's templates (each one document and period) and [references/data-room-template.md](references/data-room-template.md), and adapt to this company: keep the templates that apply, skip those that do not (no employees: no payroll registrations or employment agreements; no debt: no loan agreements), skip what is already met, and add one-off requests for what this company needs that no template covers (a material contract, an earlier fiscal year, a second bank account), each tagged `data-room` and with the tag of its section's folder in the Data room lens. When a fact needed to decide is not on file (is the company GST/QST registered? its year end?), ask the person instead of guessing. Completion: a table the person has reviewed, by section: each request, whether it comes from a template (its id) or is a one-off (its tags), its period, priority and who to ask; and what was skipped and why.
4. **Raise the requests.** After the person confirms the table, in the organization's own workspace: `aletia.expect.write` `apply_template` once per kept template, and `create` for the one-offs, several at once, each asked of the person or a colleague (`addresseeDid` from `aletia.people.read`). A request raised from a template names no one; tell the person who should supply it. Completion: the request identifiers returned, by section.
5. **Triage and bring in.** Match each candidate document in the personal space to a request, by what the document is (its content, not its file name or folder), and triage it ([below](#triage-before-bringing-anything-in)). Show the match table: document, where it is, triage outcome, the request (or the section when none fits yet), why. A needed document that answers no raised request gets a one-off request first (step 4's rules, after the person confirms). After the person confirms, bring the needed ones in with `tag.documents.bring`, or `aletia.supply.write` with the file, each filed against its request (`fileTo`); the Data room lens then hands each to the back office, which files it in its section of the data room index. Completion: the identifier returned for every document added and the request it was filed against, and what was left out and why.
6. **Report.** With `aletia.lens.read` through the Data room lens (`gaps`, `detail: full`) and `tag.knowledge.read` (`dataroom`, the data room index, once listed, else `facts` and `documents`): per section, what is filed and met, what is filed and awaiting review, what is missing, and the facts read and any conflicts between documents. End with what to ask the person next, most important first: the missing documents, the facts nobody could confirm, and who in the organization could supply each.

## Triage before bringing anything in

Every document found is one of three, decided before anything is brought in:

| The document | Outcome |
| --- | --- |
| **Needed:** it answers a request, or clearly belongs in a section of this company's data room | Bring it into the organization's workspace and file it against its request, raising a one-off request first when none fits (step 5) |
| **Not needed, but carries relevant company facts** (a superseded registration showing the old address, an email confirming the year end) | **Knowledge only:** leave it where it is; do not bring it in or store it. Tell the person which facts it holds and where it is |
| **Neither** (duplicates, drafts superseded by a signed copy, personal or unrelated files) | Leave it where it is; do not bring it in or store it |

**A knowledge-only intake is planned, not available.** It would read such a document's facts into company knowledge without keeping the file. No tool does that today, so never bring a knowledge-only document in; report its facts to the person and leave it in their personal space.

Tell the person, briefly, what was left out and why, and which useful facts the knowledge-only documents hold.

## Output

- The request table by section: identifier, label, template or one-off, period, asked of, state, documents filed.
- The match table with each document's triage outcome, and the identifiers returned for every write.
- The gap report: missing documents, unconfirmed facts, conflicts, and what to ask next.
- What could not be read or was refused, in the tool's own words.

## When something is missing or wrong

- **Not signed in or token refused:** ask the person to reconnect the TAG connector in their client (OAuth through the TAG login). Never ask for a password or token in the chat.
- **A landing tool is not listed:** say which one, use the fallback in the bindings table, and never simulate its answer.
- **The Data room package is not applied** (no Data room lens or templates in the workspace): say so, and who in the organization could apply it; never make a lens or templates to stand in for it, and raise or file nothing until it is applied.
- **No personal-space source connected:** ask the person to attach the files or connect their drive in their client; never ask for storage credentials.
- **Conflicting documents or facts** (two different year ends, two cap tables): bring in neither silently; show both with where each came from and let the person choose.
- **A document holds more than its section needs:** flag it before bringing it in; the person decides whether to redact or withhold it.
- **A question needs a professional's judgement** (whether a filing was required, a tax position): say so; the skill reports what is on file, not advice.
