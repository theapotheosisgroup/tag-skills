# Changelog: tag-concierge

All notable changes to the `tag-concierge` package. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html) under the [package versioning rules](../README.md#versioning). Each release is tagged `tag-concierge@<version>` and published as a GitHub release.

## [Unreleased]

## [0.3.0]

### Changed

- governance-concierge 0.2.0 names only the tools a TAG Harness chat holds: the Aletia MCP tools and the organization's own connectors. It no longer uses the TAG Back Office tools `tag_overview`, `work_status` and `ask_tag` (`tag.context.overview`, `tag.work.status`, `tag.request.ask`). It orients with `organizations` and `nexus` (`aletia.organizations.read`, now required, and `aletia.nexus.read`), reads what is open and what TAG is doing with `lens` and `arc`, lists the organization's connectors with `connectors` (`aletia.connectors.read`, new in the capability registry) and uses their tools where the client offers them, and asks TAG or another organization for work by raising a confirmed request with `expect` (`aletia.expect.write`) in the nexus the two share. Where a skill it uses names a tool the conversation does not hold, it reads the same records with an Aletia tool or says what cannot be read.

## [0.2.0]

### Changed

- Bundles governance-data-room 0.2.0 from `tag-governance` 0.2.0: the data room is the back office's Data room package applied to the organization's own workspace; the skill raises requests from its templates, files every document against its request, and never creates a lens.

## [0.1.2]

### Added

- Bundles governance-data-room 0.1.0 from `tag-governance`: the organization's own data room and company knowledge (a lens made for the use case, what to expect, bringing documents in from the personal space, triage, what is missing).

### Changed

- governance-concierge 0.1.2: the Concierge is the person's front door. It keeps routine work (what is waiting on them, what was sent to them, where a document is, their skills), breaks specialist work into one piece per assistant and hands each to the matching assistant where the client allows sub-agents (in the TAG Harness, its finance, governance and knowledge assistants and the organization's own agents), else does it with the matching skill. Work for TAG or another organization goes only through the shared workspace as a request (`tag.request.ask`, the TAG connector's `ask` or `assistants`), never from one organization's Concierge to another's. The organization's own data room or company records route to governance-data-room; a due-diligence request list between two parties still routes to tag-due-diligence.

## [0.1.1]

### Changed

- One default agent for asking for work and doing it: the TAG Harness folded its Organization assistant into the Concierge, and this package now carries the same single instruction set. governance-concierge 0.1.1 asks for work (what is waiting on the person, what was sent to them, asking TAG or another organization to get something done) and does the organization's own back-office work as drafts, with the matching skill of `tag-finance` or `tag-governance` when the client has it loaded, organization to organization. In the TAG Harness the person's skill profile decides which skills are on by default; access stays aletia's check.

## [0.1.0]

### Added

- First package release, in the [Agent Plugins 1.0.0](https://agent-plugins.org/specification) format: the Concierge agent. Ships governance-concierge 0.1.0 (its instructions) with the skills it uses, bundled from their home packages: governance-task-management, governance-knowledge-synthesis, governance-search-strategy and governance-source-management, all Foundation.
- `mcp.json` declares the TAG MCP (`tag`) and the Aletia MCP (`aletia`), remote Streamable HTTP servers the client authorizes with OAuth through the TAG login. The main archive targets production; `tag-concierge-0.1.0.develop.tar.gz` targets develop.
