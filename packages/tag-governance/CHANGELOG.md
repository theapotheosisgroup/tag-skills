# Changelog: tag-governance

All notable changes to the `tag-governance` package. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html) under the [package versioning rules](../README.md#versioning). Each release is tagged `tag-governance@<version>` and published as a GitHub release.

## [Unreleased]

## [0.1.2]

### Added

- governance-data-room 0.1.0 (Foundation): build and keep the organization's own data room and company knowledge. The agent surveys the person's personal space and the workspace, decides which documents this company should have on file (a template for a small Quebec or Canadian company as guidance, with periods per kind, not a checklist), creates (or reuses, and widens when needed) a lens for the data room use case in the organization's own workspace with the document kinds of those documents (`lens` `save` with the planned `filter.documentKinds`) before bringing any in, raises them as expectations (`expect`), brings the needed documents in and files each (`supply`, or the planned personal-space tool `documents_bring`), leaves out the documents the data room does not need without storing them, telling the person which facts they hold, and reports what is missing and what to ask next, from the back office's data room index once the `knowledge` tool's `dataroom` action lands. New capabilities: `aletia.organizations.read`, `aletia.lens.write` and `tag.knowledge.read` (mapped), `tag.documents.personal.find` and `tag.documents.bring` (proposed, TAG's Documents service in tag-connectors). The tag-concierge package bundles it.

## [0.1.1]

### Added

- `mcp.json` declares the TAG MCP (`tag`) and the Aletia MCP (`aletia`), remote Streamable HTTP servers the client authorizes with OAuth through the TAG login, so loading the package wires up the tools the skills name. The main archive targets production; `tag-governance-0.1.1.develop.tar.gz` targets develop. No skill changed.

## [0.1.0]

### Added

- First package release, in the [Agent Plugins 1.0.0](https://agent-plugins.org/specification) format, with 4 Governance skills at version 0.1.0. Foundation: governance-task-management. Structure adds governance-triage-nda and governance-vendor-check. Turnkey adds governance-review-contract. Requires `tag-knowledge` for the knowledge skills that vendor checks and contract review depend on.
