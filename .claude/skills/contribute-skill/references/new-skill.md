# A new TAG-original skill: every file it touches

Read this for a new skill only. The rules are in [CONTRIBUTING](../../../../CONTRIBUTING.md#adding-or-changing-a-skill); this list says where each one lands. Copy the shape of [finance-variance-analysis](../../../../skills/finance/finance-variance-analysis/SKILL.md), a typical finance skill, but write the content from the interview, not from that skill.

## 1. Pick the pillar and the name

- The pillar is the service the work belongs to: `finance`, `people` or `governance`. `people` has no package yet ([packages/README.md](../../../../packages/README.md#packages-and-tiers)): for a first People skill, stop and ask the contributor to bring in the code owner.
- The name is `<pillar>-<short-name>`: lowercase letters, digits and single hyphens, at most 64 characters. Run `ls skills/*/` and pick a name no other skill uses.
- The folder is `skills/<pillar>/<name>/`. It holds `SKILL.md`, `tag-skill.json` and only the `references/`, `scripts/` and `assets/` it needs. A TAG-original skill has no `LICENSE` or `NOTICE.md`.

## 2. Write SKILL.md

Frontmatter, and no other fields:

```yaml
---
name: finance-<short-name>
description: <What it does, in the contributor's terms>. Use when <the requests from the interview>. Not for <the nearest other skill's job> (use <that skill>).
license: UNLICENSED (TAG original).
compatibility: <Optional: scripts it needs, and for each type of system it reads, that it uses a connection found at run time or else what the person gives.>
---
```

The description is at most 1024 characters. It is the only text an agent reads to decide whether to use the skill, so it names the requests that should select it and the nearest ones that should not.

Body sections, in this order:

1. `# <Title> (TAG)` and one paragraph on what the skill is for and its main rule.
2. `## Context you need, and where it comes from`: a table of inputs and company facts, and their sources (SKILL.md step 2).
3. `## Capability bindings`: a table of capability, status and use. Every capability exists in [docs/integration/capabilities.json](../../../../docs/integration/capabilities.json) and is written in backticks. Copy its status (`mapped` or `proposed`) from that file: it is the library's status today, and it never takes a read out of the skill. If the workflow needs a capability that is not there, never invent one: the skill works from a file the person gives it, and the pull request asks the code owner to decide (SKILL.md step 2).
4. `## Procedure`: numbered steps, each ending with its completion condition. Each human point from step 3 of SKILL.md is a step that stops and names the role, what the role receives and what the skill does meanwhile; each step a person does by hand waits for that person. The final human point is a hard stop (SKILL.md step 3). Each type of system it reads follows the five rules of SKILL.md step 5.
5. `## Output`: what it produces, with the evidence each item points to. For amounts, follow SKILL.md step 5: each calculated amount shows its formula in words, its inputs with their sources, its result and any marked estimate. Each amount says whether it came from a connection or from the person.
6. `## When something is missing or wrong`: missing inputs, differences that do not resolve, no connection of the type needed, refused operations, and when review is required. Each human point has an entry here that says who decides and what happens meanwhile. Thresholds are company facts, never written as numbers.
7. `## References`, only if the skill has `references/` files. Links stay inside the skill's folder.

## 3. Write tag-skill.json

Fill in every field of [the schema](../../../../schemas/tag-skill.schema.json):

| Field | Value |
| --- | --- |
| `name` | The skill name |
| `version` | `0.1.0` |
| `domain` | The pillar |
| `priority` | `P0` for the first financial-reporting workflow, otherwise `P1` |
| `audiences` | Any of `tag-operations`, `client-finance`, `client-legal`, from interview question 2 |
| `invocation` | `model`, unless the contributor wants it used only when asked for by name (`user`) |
| `capabilities` | One entry per capability in SKILL.md: `name`, `required`, `use` |
| `inputs`, `outputs` | From the interview, matching the SKILL.md tables |
| `dependencies` | `{ "skills": [], "runtime": [] }`, plus any skill or interpreter it needs; name each one in SKILL.md too |
| `sideEffects` | `none`, `read`, `draft` or `authorized-write` (meanings in the schema) |
| `review` | `required: true`, and one condition per human point, matching the procedure and "When something is missing or wrong" |
| `provenance` | `[]` |

## 4. Put it in a package and a profile

- Add `{ "name": "<name>", "tier": "<tier>" }` to the pillar's home package, `packages/tag-<pillar>/plugin.json`. Do not ask the contributor for the tier ([tiers](../../../../packages/README.md#packages-and-tiers)): use `turnkey`, and write in the pull request "Tier set to turnkey by default. Code owner: please set the tier."
- Add `- <name>: <what it does>.` under `## [Unreleased]`, in an `### Added` section, in that package's `CHANGELOG.md`. Leave the package `version` alone: the code owner decides when to release.
- Add the name to `profiles/<pillar>.json`.

## 5. Update the lists and counts

A new skill changes these. The tests fail until each one is updated:

- [README.md](../../../../README.md): a row in the Catalog table, in the same format as its neighbours; the skill count in the repository status line, the Status table and the Profiles table (`backoffice` and the pillar's own row); the count in the Packages table ("The 9 `finance-` skills"); for a TAG-original skill, every place that counts or names the TAG-original skills (`grep -n "TAG-original" README.md` finds them).
- [skills/README.md](../../../../skills/README.md): the pillar's row.
- [packages/README.md](../../../../packages/README.md#packages-and-tiers): the tier table.
- `tests/repository.test.js`: add the name, in name order, to the pillar's list (`FINANCE` or `GOVERNANCE`) and to `ORIGINAL`, the list of TAG-original skills. Raise the number of TAG-original skills in the title of the first test. Raise the catalog's skill count, and the number in that test's title.
- `scripts/smoke-skills-cli.js`: `EXPECTED_SKILLS` and the count in its header comment.
- [tests/selection/cases.json](../../../../tests/selection/cases.json): one case per request from interview question 1, with the audience and the new skill as `expect`.

Search for the current count (`grep -rn "<count>" README.md skills/README.md tests/ scripts/`) to find every place it is written.

Done when `npm run catalog:generate` has run and every check in step 8 of the skill passes.
