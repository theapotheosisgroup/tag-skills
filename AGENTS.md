# tag-skills: agent instructions

Organization standards apply and are not repeated here: [theapotheosisgroup/.github standards](https://github.com/theapotheosisgroup/.github/tree/main/standards), especially [AGENTS-AND-SKILLS](https://github.com/theapotheosisgroup/.github/blob/main/standards/AGENTS-AND-SKILLS.md). The repository contract is in [README.md](README.md) and [ARCHITECTURE.md](ARCHITECTURE.md).

## Commands

`npm ci`, then `npm run format:check`, `npm run lint`, `npm run typecheck`, `npm test`, `npm run test:smoke`; `npm run release:dry-run` builds and verifies package archives without publishing. CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) runs the same, plus the skill-script tests on Python 3.10. Needs Node from `.nvmrc` and `python3` ≥ 3.10.

## Invariants

- Published skills are back-office G&A only and live in `skills/<pillar>/<pillar>-<name>/`, pillars `finance`, `people`, `governance` ([ADR 0004](docs/adr/0004-pillar-categories-and-prefixes.md); naming in [CONTRIBUTING](CONTRIBUTING.md#naming-and-layout)); no engineering or authoring skills. [`scripts/lib/validate.js`](scripts/lib/validate.js) and [`scripts/lib/repository.js`](scripts/lib/repository.js) define what is valid. Never add a skill, or loosen the validator, to make CI pass.
- After changing anything under `skills/` or `profiles/`, run `npm run catalog:generate` and commit `catalog.json`; CI fails on a stale catalog. Adding or removing a skill also changes the counts and name lists pinned in `tests/repository.test.js`, `scripts/smoke-skills-cli.js` and the README (catalog, profiles, status). When the statement script's output changes on purpose, regenerate `docs/finance/examples/` (command in its test).
- Every published skill has exactly one home in a `packages/<name>/plugin.json` (Agent Plugins 1.0.0; the vendored schemas in `schemas/vendor/` are hash-pinned, never reformat them); agent packages also bundle the skills they use (`"from"`), and every package ships the shared `packages/mcp.json`, rendered per environment because Agent Plugins expands nothing in a URL ([ADR 0006](docs/adr/0006-mcp-servers-and-agent-packages.md)). A changed skill bumps its `tag-skill.json` version; releasing bumps the package version with a CHANGELOG section, by the rules in [packages/README.md](packages/README.md#versioning) ([ADR 0005](docs/adr/0005-agent-plugins-packages-and-releases.md)). Merging a bump to `develop` publishes it; never edit or delete a published `<package>@<version>` release.
- Forked skills keep their upstream `LICENSE` byte-for-byte and a `NOTICE.md`; provenance and hashes live in `upstreams.lock.json` ([maintenance guide](docs/maintenance.md)). Never `npx skills add` an upstream collection into `skills/`.
- Capabilities a skill names must exist in `docs/integration/capabilities.json`; mark unbound ones proposed and never describe a mocked contract as a live binding.
- Finance scripts use exact `Decimal` arithmetic and never plug a difference; fixture expectations in `tests/fixtures/finance/` are derived by hand, not from script output.
- Never call an organization a "practice", "firm" or "workspace" in user-facing text (workspaces are aletia "nexuses").
- Test fixture skills live only in `tests/fixtures/skills/` and must keep `metadata.internal: true`; without it the Skills CLI offers them to anyone installing from the repository root (it falls back to a recursive search when `skills/` is empty).
- Skills and packages contain no credentials, no MCP headers or URLs with tokens, and no direct write path to a business record; access and entitlement are aletia's check, never a skill's or a tier's.
- Use the Skills CLI from `node_modules/.bin/skills` (pinned in `package-lock.json`), never an unversioned `npx skills`.
- `skills` in tag-backoffice (`agents/pillars/skills.py`) are Python domain handlers, not Agent Skills; they stay there.

## Maintaining this file

Keep this file for knowledge useful to almost every future agent session in this project.
Do not repeat what the codebase already shows; point to the authoritative file or command instead.
Prefer rewriting or pruning existing entries over appending new ones.
When updating this file, preserve this bar for all agents and keep entries concise.
