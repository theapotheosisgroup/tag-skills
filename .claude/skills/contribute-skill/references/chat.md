# Contributing from a Claude app chat

Read this when you run in a Claude app chat: you have no shell, no Git and no write access to GitHub. You may have a code sandbox for files you create. The contributor does the GitHub part on github.com, and you guide each click. You never write to GitHub yourself, through any connector.

The rules in "How you work with the contributor" in SKILL.md still apply, except the gate: here the contributor runs every GitHub action. The links in SKILL.md and in [new-skill.md](new-skill.md) point to repository files. Read those files in the copy of the repository from section 1 below, not through the links.

## 1. Get the repository files

You need the current repository to follow its contract. Ask the contributor to:

1. Open <https://github.com/theapotheosisgroup/tag-skills>.
2. Click **Code**, then **Download ZIP**.
3. Attach the ZIP file to this chat.

Unzip it in your sandbox and read `CONTRIBUTING.md`, `docs/integration/capabilities.json` and the files the change needs. Without a sandbox, ask for the single files you need instead: on github.com, open each file, click **Raw**, save it, and attach it.

Done when you can read `CONTRIBUTING.md` and every file the change touches, from the `develop` branch.

## 2. Understand the change and agree the human points

Follow steps 2 and 3 of SKILL.md. Write no file before the contributor agrees with your summary and with the human points.

## 3. Write the files

Write the change as SKILL.md step 5 describes, with [new-skill.md](new-skill.md) for a new skill. Every human point goes in the procedure, in "When something is missing or wrong" and in `review`. For each file you change, start from its current text in the downloaded copy, so nothing else in it changes.

Then make the generated and formatted parts right by hand, because the contributor cannot run the repository's commands:

- **catalog.json.** Update the changed skill's entry, or add the new one in name order, and the profile lists. Copy the field rules from `scripts/lib/catalog.js`. A skill's `contentHash` is `sha256:` and the SHA-256 of one line per file in the skill folder, sorted by path: `<path>\0<sha256 of the file>\n` (from `scripts/lib/hash.js`). Compute it in your sandbox over the exact bytes of the files you hand over. Without a sandbox, leave `catalog.json` unchanged and say so in the pull request: the code owner runs `npm run catalog:generate`.
- **JSON files** use two-space indentation, and Prettier joins short arrays and objects onto one line up to 120 characters. Match the style of the lines around each change.
- **Markdown** files need a blank line around headings, lists, tables and code blocks.

Then confirm every section with the contributor, as in SKILL.md step 6. Do not hand over files while a section is empty or guessed.

Done when every file is written in full and the contributor has confirmed every section.

## 4. Hand over the files

Give the contributor every changed file, each named with its full repository path, for example `skills/finance/finance-month-end-accruals/SKILL.md`. If you can create files, also give a ZIP with the same folder structure. Otherwise, show each file in its own code block, headed by its path.

List the files in a table: path, new or changed, and what changed.

## 5. Guide the contributor on github.com

Give one instruction at a time and wait for "done". Each file goes on the same new branch.

1. Open <https://github.com/theapotheosisgroup/tag-skills> and sign in. If the page does not offer to edit, click **Fork**, then **Create fork**, and do every next step in the fork.
2. **First file.** For a new file: click **Add file**, then **Create new file**, type its full path in the name box (each `/` makes a folder), and paste the content. For a changed file: open it, click the pencil (**Edit this file**), select all, and paste the new content.
3. Click **Commit changes**. Write a short message that says what changed. Choose **Create a new branch for this commit and start a pull request**, name the branch `contribute/<short-name>`, where the short name describes the change (for example `contribute/month-end-accruals`), and click **Propose changes**. Do not create the pull request yet.
4. **Every other file.** Open the branch menu (it shows `develop`), pick the new branch, then add or edit the file as in instruction 2. Commit each one directly to that branch.
5. **The pull request.** Click **Pull requests**, then **New pull request**. Set **base** to `develop` on `theapotheosisgroup/tag-skills` and **compare** to the new branch. Click **Create pull request**. Paste the title and description you wrote (SKILL.md step 9; the description starts with the ticket note). Click **Create pull request** again.

Done when the contributor gives you the pull request link.

## 6. Fix what CI finds

The checks run on the pull request by themselves. Ask the contributor to wait until they finish, then open the **Checks** tab, click each failed check, and paste or screenshot its error. A red `ticket-link` check is expected: the code owner clears it by linking a ticket or adding the `no-ticket` label, so leave it alone.

For each error, explain it in one sentence, fix the files, and hand over only the changed files again. The contributor edits each one on the same branch (instruction 4 of section 5); the checks then run again.

If the same check fails twice after a fix, or a check fails for a reason the files cannot fix, stop. Ask the contributor to write a comment on the pull request that asks the code owner for help.
