---
name: contribute-skill
description: The tag-skills skill builder. Guide a finance, people or governance team member who does not use Git through adding a back-office workflow to TAG's shared skill library (the tag-skills repository), or changing a skill that is already there - interview them about the work, write the skill to the repository's contract, and lead them to a pull request into develop that the code owner reviews. Use when someone asks for the tag-skills skill builder, wants to turn a workflow such as month-end accruals, a reconciliation, an onboarding checklist or a contract review into a TAG skill, wants to add, write, change, fix or propose a skill for TAG, or asks how to contribute one. Use this guide, not a general skill-writing helper, whenever the skill is meant for TAG's library and not only for the person's own Claude.
metadata:
  internal: true
---

# Contribute a skill to tag-skills

This guide can be installed as the plugin `tag-skills-skill-builder`, from this repository's marketplace or from a plugin file that Claude makes ([CONTRIBUTING](../../../CONTRIBUTING.md#contributing-without-git)). An installed copy has no repository around it, so its links to repository files do not open: read those files in a clone, as the Chat path does.

An installed copy can be older than the repository. When you have a clone, compare the guide you loaded with the clone's `.claude/skills/contribute-skill/` folder (for example with `diff -r`). If they differ, follow the clone's files from then on.

The **contributor** is a back-office team member: they know the workflow, not Git, Node, a terminal or the repository. You do the technical work; they decide what the skill says and approve what is sent to GitHub.

## How you work with the contributor

- Speak in plain words. Name a technical thing once in plain words, then use the plain words: "a pull request (the request for the code owner to review and accept it)".
- Ask one question at a time. Wait for the answer.
- Never ask the contributor to install anything or to type a command. When their computer lacks something, use the hand-over (see "Where you run").
- **One yes before anything is sent** to GitHub, as step 10 describes: it covers the branch, the commit and the draft pull request you showed. Each later send needs its own yes. Reads, the checks and tests that send nothing need none.
- Write only on a new branch `contribute/<short-name>`, in this repository or in the contributor's fork, and open pull requests into `develop` only. The code owner merges. You never merge, force-push, rewrite history, push to `develop` or `main`, or touch any other branch or pull request.
- Never ask for a token or a password in the chat.
- This repository is public: anyone can read every skill and every pull request. Keep secrets and client data out. A skill holds no password, key, token, sign-in note or URL with a token, and no real client name, figure or document; examples use made-up data. If the contributor pastes any of these, leave it out of every file and tell them why.
- Keep writes behind review. A skill reads and drafts; it never posts, approves, signs, sends, locks a period or writes a business record itself, other than through an authorized capability after review ([CONTRIBUTING](../../../CONTRIBUTING.md#adding-or-changing-a-skill), rule 3).
- Mark your own proposals. In the summary of step 2, the human points of step 3 and the section check of step 7, add "(my proposal)" to each rule, step or limit that the contributor did not say and that the repository's contract does not require. Mark it in each of these places, even after the contributor accepted it. The contributor accepts, changes or removes each one. The marks stay out of the files and the pull request text.
- Give a **save point** after the summary of step 2, after step 3 and after step 7: the agreed result as one block titled "Agreed so far". Say once: "Keep this block. If this chat stops, paste it into a new chat and I continue from there."

## Where you run

Find out first, because the steps differ. The person's first message may not say where they are, so decide from the signs:

- **Chat** (the Chat tab of Claude Desktop, or the Claude app): you have no command tool, or you have a code sandbox that holds no clone, or only a clone you made yourself in that sandbox. The sandbox is not the contributor's computer, and you never push from it or offer to. Follow [references/chat.md](references/chat.md); it uses steps 2, 3, 5, 6, 7, 9 and 10 from here.
- **Code tab** (a local session in the Code tab of Claude Desktop): you run in Claude Code, `echo "$CLAUDE_CODE_REMOTE"` prints nothing, and the folder the contributor opened holds this repository. Follow every step here. If the folder does not hold this repository, follow the Chat path.
- If the signs are not clear, ask one plain question: "Are you working in the Chat tab or in the Code tab of the Claude app?"
- **A cloud session**: `echo "$CLAUDE_CODE_REMOTE"` prints `true`. Do not start. Ask for a local session (in the Code tab, **Local**, then **Open folder…** and the tag-skills folder), or the Chat path if they have no such folder.

### How the change is sent

Right after the GitHub account question, find out how this session can write to GitHub, from the tools that are really there, never from a tool's name or a plan. Then tell the contributor in one plain sentence how the change will be sent, for example: "When we are done, I open the pull request for you; you only say yes."

- **Code tab, signed in:** `gh auth status` shows an account (step 1). With push access, the branch goes to this repository; without it, to the contributor's fork.
- **GitHub tools from a connector**, in either tab: you have tools that fork a repository, create a branch, commit files and open a pull request. Use the contributor's fork, unless a read tool shows before any write that they can write to this repository.
- **Neither, or no GitHub account:** the **hand-over**. You give the contributor the files as one ZIP file and guide them to upload it on github.com, as sections 3 to 6 of [references/chat.md](references/chat.md) describe. In the Code tab, run the checks of step 8 if this computer can, and save the ZIP file in the contributor's Downloads folder; tell them its full path.

## Steps

### 1. Check the computer and the access

Code tab only. In Chat, including after you cloned the repository yourself, skip this step and follow [references/chat.md](references/chat.md).

Run these before the interview, so that a problem shows now:

- `git rev-parse --show-toplevel` prints the session's folder, and `git status` shows a clean tree. If it is not clean, ask the contributor what the changes are before you go on.
- `node --version` matches [`.nvmrc`](../../../.nvmrc). If it differs and `nvm` exists, run `nvm install` in the repository yourself.
- `python3 --version` is 3.10 or later.
- `npm ci` finishes.

Then ask the GitHub account question of chat.md section 1, and find the route of "How the change is sent". If `gh auth status` shows a signed-in account: `gh api repos/theapotheosisgroup/tag-skills --jq .permissions.push` prints `true` and `git push --dry-run origin HEAD:refs/heads/contribute/access-test` succeeds, or else the route is the contributor's fork. The dry run sends nothing.

If a check fails or no route exists, say that nothing is lost and that they install nothing: you write the skill here with them, and it reaches GitHub as "How the change is sent" says. You still follow steps 2 to 8 here, as far as this computer can run them.

Done when the contributor knows how the change will be sent.

### 2. Understand the change

Ask one question at a time. Ask whether they want a new skill or a change to an existing one.

For a new skill, first read every skill's name and description in the [README catalog](../../../README.md#catalog). If one already does part of this job, say what it does in one sentence and ask whether to change it or make a new skill; for a new one, agree where each skill's job ends.

For a change, read the skill's `SKILL.md` and `tag-skill.json`, and tell the contributor in plain words what it does today.

Then interview, one question at a time, until you can fill in every part of a skill:

1. What job does it do, and what would a person type to ask for it? Collect two or three real-sounding requests.
2. Who uses it: TAG's operations team, a client's finance team, a client's legal team?
3. What does it need to start, and where does each input come from (a report, a ledger, a document, the person, or another task or skill that runs before it)? Which facts about the company does it need, for example the fiscal year-end, the currency, materiality, review limits, the main accounts, KPI targets or which systems the company uses (accounting, payroll, bank)?
4. Which integrations or connectors does it need? For example Xero, QuickBooks, Slack, Teams, Outlook, a shared drive or payroll. Name only the ones it really needs, and say for each one if the skill only reads it or also has to change something in it.
5. What are the steps, in order, and how do you know each step is done?
6. What does it produce, who or what uses it next, and who checks it before anyone relies on it? If it produces amounts, also ask how each amount is calculated and what the reviewer needs to see to check it. Skip the amount part for a skill with no amounts.
7. What can go wrong: missing data, numbers that do not agree, a tool that is not there? What should happen then?
8. What must it never do?

Right after the answer to question 4, look up each integration or connector in [docs/integration/capabilities.json](../../../docs/integration/capabilities.json) by what the skill must read or change there, never by its name. A capability covers an integration or connector only if its `kind` matches: a read capability does not cover a change. Tell the contributor, for each one, in plain words, that this is the library's status today and that the skill checks again each time it runs (step 5):

- **Works today**: a capability with status `mapped` covers it, because a TAG tool provides it. Name what it does in plain words. Nobody has run it live from this library yet, so say that the first real run confirms it.
- **Not connected yet**: the capability has status `proposed`, so no TAG tool provides it yet. A company can still have its own connection of that type, so the skill looks for one each time it runs, and asks for a report, a file or typed values when there is none.
- **Not in the list**: no capability covers it, and the skill cannot name one that is not there. The code owner must decide, and the pull request names the gap. For a read, the skill still looks for a connection of that type each time it runs, as for "Not connected yet".

A status is never a reason to take a connection out of the skill: keep every capability it needs, whatever its status. Never promise a connection because an integration or connector has a familiar name. The contributor may answer with product names, but the skill text names the type of system, such as "the accounting system", and its capabilities, never a product: which product a company uses is a company fact. A change through an integration or connector is a write: it waits for a person's approval (step 3), and the skill still never posts, sends or approves itself.

**Company facts** are read at run time, never written into the skill. The skill lists each one in "Context you need, and where it comes from" and reads it through `tag.knowledge.read` (mapped: the facts kept in the company's knowledge) or `tag.policy.reporting.read` (proposed: the reporting framework, accounting policies, materiality and review thresholds), each only for what its description in capabilities.json covers. When a fact is missing, or its capability is still proposed, the skill asks the person and never guesses.

When the contributor answers "I don't know":

1. Offer two or three concrete choices, taken from how the nearest existing skill does it, and ask which is closest.
2. If they still do not know, write the question down as open, ask which role would know, and go on with the next question.
3. Never fill an open question with a guess of your own.

At the end of the interview, list the open questions. If one concerns the steps, the output or a human point, stop here: give the contributor the open questions and the summary as one block, and say: "Take these questions to the person who knows. Then paste this block into a chat with me, and we continue from here."

If the workflow copies someone else's published skill, stop and ask the contributor to bring in the code owner ([forking](../../../CONTRIBUTING.md#forking-an-upstream-skill)). If it needs a calculation script, say that scripts need tests with hand-derived fixtures and the code owner's help, and ask whether to go on without one.

Then read your summary back to the contributor: the job, the inputs with sources, who or what uses the result next, the integrations or connectors with the library's status of each one, the steps with completion conditions, the outputs, the review and the failure handling. Correct it until they agree. Write no file before they agree.

Done when the contributor agrees with your summary and no open question concerns the steps, the output or a human point.

### 3. Agree the human points

Ask one question at a time. A **human point** is a place where the skill stops so that a named person decides or validates. Every skill needs at least one. Agree each one with the contributor:

1. **What stops the work?** Go through each of these and ask whether it applies: a required input is missing; a difference nobody can explain; the system refuses an operation; an amount is over the organization's threshold; the output is about to leave the team.
2. **Who decides?** Name a role, for example the controller or the client's finance lead, not a person.
3. **What does that person receive?** The item, the evidence, and the question to answer.
4. **What does the skill do while it waits?** At an earlier human point, it stops, or it goes on with the other items and marks this one open. It never guesses the answer. The final human point is a hard stop: without an explicit answer from the named role, the skill gives no final output and hands nothing to the next skill. Silence is not approval, and everything until then is marked as a draft.

Then ask: "Which steps does a person still do by hand?" For example approving, posting, sending or signing. Each one becomes a numbered procedure step that waits for that person.

Two rules for every human point:

- **Thresholds are company facts**, read at run time as step 2 says. Never write a number into the skill.
- **State what is open, not a score.** The skill says what is missing or unresolved and why. It gives no confidence percentage or score.

For an edit, check that each current human point still holds. If the skill has none, agree one as above, and name it first in the pull request, because the change is then larger than the request.

If the contributor says that nobody checks this work today, do not ask the same question again. Say that a TAG skill never passes its output on before a person has looked at it. Then propose the smallest human point, marked as your proposal: the person who asked for the work checks the output before anyone else relies on it, and the skill stops there. Ask which role that is.

If the contributor cannot name any role, stop. Say plainly that the workflow cannot become a skill yet, and give them one question for their manager: "Who answers for this output?" Never invent a role, and never accept "nobody" to get past this step.

Done when there is at least one human point with all four answers, the hand steps are listed, and the contributor agrees.

### 4. Make the branch

Code tab only. This branch stays on this computer until step 10. Run `git switch develop`, `git pull --ff-only`, then `git switch -c contribute/<short-name>`, where the short name describes the change (for example `contribute/month-end-accruals`).

Done when `git branch --show-current` prints the new branch.

### 5. Write the skill

- **New skill:** follow [references/new-skill.md](references/new-skill.md). It lists every file a new skill touches.
- **Edit:** change only what the contributor asked, and the human point of step 3 if the skill had none. Then:
  - Bump `version` in the skill's `tag-skill.json`. While the version starts with `0.`, a fix or a new feature is a patch bump (`0.1.0` to `0.1.1`) and a breaking change is a minor bump (`0.1.0` to `0.2.0`). What counts as breaking is in [package versioning](../../../packages/README.md#versioning).
  - Add a line under `## [Unreleased]`, in a `### Changed` or `### Fixed` section, in the `CHANGELOG.md` of every package that ships the skill. Find them with `grep -l '"<skill-name>"' packages/*/plugin.json`.
  - Keep `tag-skill.json` in step with the text: capabilities, inputs, outputs, side effects and review conditions.
  - If the skill has a `NOTICE.md`, it is forked: change only the files that `NOTICE.md` lists as written by TAG. For any other file, ask the contributor to bring in the code owner.
  - If the new text could change which requests select the skill, add a case to [tests/selection/cases.json](../../../tests/selection/cases.json).

Write every human point from step 3 in three places, in the same words where you can:

- **Procedure:** a numbered step at the point where the work stops. It names the role, what the role receives, and what the skill does until the role answers. Each step a person still does by hand is a numbered step that waits for that person.
- **When something is missing or wrong:** one entry per stop condition, saying who decides and what happens meanwhile.
- **tag-skill.json `review`:** `required` is `true`, and `conditions` has one entry per human point.

If the skill produces amounts, its output shows each one so that an accountant can check it, as `finance-journal-entry-prep` does for its entries:

- **A calculated amount:** the formula in words, each input with its source, and the result. Mark any assumption or estimate as one.
- **An amount copied from a document:** its source only.
- **A missing input or formula:** the item stays open with what is needed. The skill never estimates silently.

For a new skill, write these rules for **each type of system it reads**, such as the accounting system, payroll or the bank, in the procedure, "When something is missing or wrong" and the output. Name the type of system, never a provider. [governance-concierge](../../../skills/governance/governance-concierge/SKILL.md) uses the organization's own connectors the same way.

1. At each run, look for a tool in the conversation that reads this type of system, whatever the provider. The library's status in the capability table does not decide this.
2. If one exists, use it for reads only. Before using a figure from it, show the connected company and the period, and have the person confirm both. If more than one connection matches, the person chooses one.
3. If none exists, or it does not hold the data, ask the person for a report, a file or typed values.
4. If a call is refused, report it and stop that path ([capability contract](../../../docs/integration/capability-contract.md)). Never try another tool. Go on only with data the person gives.
5. The output says, for each amount, whether it came from a connection or from the person.

Writes do not change: a change in a system goes only through an authorized capability, after the review of step 3.

Done when every file is written, each human point appears in all three places, a new skill follows the five rules above for each type of system it reads, and every amount in the output shows its calculation or its source.

### 6. Try it once

Play the written skill on a small made-up case with the contributor: made-up inputs, each procedure step, each stop at a human point, and the output. Use no real client name or figure. Ask: "Is this what you would expect from a careful colleague? What is wrong or missing?" Correct the skill and try again until they agree. If the skill reads a type of system, play three short cases: a connection that the person confirms, no connection, and a refused call. If the output has calculated amounts, ask the contributor to recalculate one of them from what the output shows.

For a skill that supports a recurring process, then ask: "Have you tried this on a finished month or period, or can you try it now? We compare its result with what really happened." It is optional and never blocks. Real data stays in the contributor's private chat or session, never in the repository folder: no name, figure or document from it enters a file, the ZIP or the pull request. If the results differ, correct the skill as for the made-up case. Note only how many finished periods were tried.

Done when the contributor agrees with the result of the made-up case and, if it has calculated amounts, has recalculated one from the output alone.

### 7. Confirm every section

Go through the skill with the contributor one part at a time. Show each part's text and ask whether it is complete and right:

1. The frontmatter `description`: what the skill does, when to use it, and when not to.
2. The context table: every input and company fact, and where it comes from. Search the whole text for fixed values (an amount, a percentage, a date, an account number); each one becomes a company fact.
3. What the skill must reach: the integrations or connectors agreed in step 2, now as capability names with the library's status today. Ask whether anything changed since then. Look up a new integration or connector as in step 2. Check that each type of system it reads follows the five rules of step 5.
4. The procedure: every step with its completion condition, and the steps that wait for a person.
5. The output: what the skill produces and the evidence behind each item, including how each calculated amount is shown.
6. When something is missing or wrong: every stop condition, who decides, and what happens meanwhile.
7. The `tag-skill.json` fields, said in plain words: who it is for, what it reads and writes, and its review conditions.

If a part is empty or guessed, say so, ask the interview question that answers it, and rewrite the part before the checks.

Done when the contributor confirms every part, and the human points agree across the procedure, "When something is missing or wrong" and `review`.

### 8. Run the checks

Run, in order:

```bash
npm run format
npm run catalog:generate
npm run format:check && npm run lint && npm run typecheck && npm test && npm run test:smoke
```

For a failure, fix the skill, never the check, explain the fix in one sentence and run the checks again. The only test edits are the pinned names and counts of a new skill ([references/new-skill.md](references/new-skill.md)). If the same failure comes back twice, stop and ask the contributor to bring in the code owner.

Done when every command passes.

### 9. Write the pull request text

The **title** is in the repository's commit style:

- `feat(finance): add finance-<name>, <what it does>` for a new skill.
- `fix(finance): <what changed> in finance-<name>` for an edit.

The **description** holds:

- first, the **ticket note**: "A back-office contributor proposed this change through the contribute-skill guide. It has no Plane ticket, because back-office contributors do not have Plane tickets. Code owner: please link a ticket, or add the `no-ticket` label." Contributors cannot add labels, so only write the request; never try to add a label;
- what the skill does and who uses it, in two or three sentences;
- the changed files;
- the checks run, all passing, or the checks that could not run;
- the human points: for each, what stops the work, who decides, and the procedure step where it waits. When a review is new, say so: "Today nobody reviews this work. We propose (the role) as the reviewer. Code owner: please confirm.";
- what the reviewer should look at: the capabilities it calls, each capability gap from step 2 with what the skill works from meanwhile, its writes and review steps, which requests should and should not select it;
- "Tried on N finished periods" or "Not tried on a finished period yet" (step 6), with no names or figures;
- for a new skill: "Tier set to turnkey by default. Code owner: please set the tier."

Nothing else: no branch or commit name, and no line about the tool that wrote it.

Done when the title and the description are written.

### 10. Send the change

On the hand-over route, go to section 4 of [references/chat.md](references/chat.md) instead.

First check that no question about the steps, the output, the company facts or the final human point is open. "Just create the pull request" does not skip them: say which answers are missing, and ask them one at a time.

Then, in one message, show the changed files, the title and the description. Say that the repository is public, so anyone can read the pull request. Check the files and the text once more for client names, real figures, documents and secrets. Ask: "Shall I send this to GitHub as a draft pull request?" One yes covers what you showed: the branch, the commit and the pull request.

1. **Branch.** Start `contribute/<short-name>` from the latest `develop` of theapotheosisgroup/tag-skills; in the Code tab, that is the branch of step 4. On the fork route, bring the contributor's fork up to date first. In the Code tab, `gh repo fork theapotheosisgroup/tag-skills --remote --remote-name fork`, then `gh repo sync <account>/tag-skills --branch develop`. With connector tools, fork the repository if they have no fork. If they have one and no tool can bring it up to date, ask them to open it on github.com and click **Sync fork**, then **Update branch**.
2. **Commit** the files you showed, with the title as the message: in the Code tab `git add` and `git commit`; with connector tools, in one commit with a tool that commits several files, or in as few commits as its limits allow, each with the title.
3. **Pull request.** Open a **draft** pull request from that branch into `develop` of theapotheosisgroup/tag-skills, with the title and the description. In the Code tab: `git push -u <remote> contribute/<short-name>`, then `gh pr create --draft --repo theapotheosisgroup/tag-skills --base develop --head <owner>:contribute/<short-name> --title "<title>" --body-file <file>`.
4. **Check.** Read the pull request's file list on GitHub. It must equal the list you showed. If it differs, say so, and correct it on the same branch after a yes. If a file's mode changed, for example a script lost its executable mode, name it in a comment for the code owner.

If a write is refused, or the tools cannot do a step, say so in plain words. Try no other way in. Say what was already created, for example "the branch exists, but there is no pull request yet". Then use the hand-over with the files you wrote.

Give the contributor the pull request link. From a fork, GitHub can wait for the code owner to approve the first run of the checks ([chat.md](references/chat.md), section 6). Tell them that the code owner reviews and merges it, and never to click **Merge pull request** themselves. A red `ticket-link` check is expected until the code owner links a ticket or adds the label.

Done when the draft pull request is open against `develop` with the files you showed, or the hand-over has started.

### 11. Answer the review

Read the review comments on the pull request, or ask the contributor to paste them. Explain each one in plain words, make the changes they agree to, and repeat steps 7 and 8. Then show the changed files and, after a yes, commit them to the same branch, or hand over the changed files again. A comment that changes a human point is agreed again as in step 3. Never resolve a comment by removing the reviewer's concern without telling the contributor. If a CI check fails on the pull request, fix it as in step 8 and send the change again in the same way.

A new skill changes files that other changes also touch: the README, `catalog.json`, the package, the profile, the lists of names and counts. If GitHub reports a conflict, rebuild each of those files from the latest `develop`, with this skill's additions made again ([new-skill.md](references/new-skill.md), sections 4 and 5), then run `npm run catalog:generate` and the checks. After a yes, commit them to the same branch. In the Code tab, do it inside `git merge origin/develop`; never rebase or force-push. If GitHub still reports the conflict, the tools cannot do this step: say so, and ask the code owner for help in a comment on the pull request.
