# The Chat path and the hand-over

Read this when you run in a chat (the Chat tab of Claude Desktop, or the Claude app), or when SKILL.md sends you to the hand-over from the Code tab. You never push from your sandbox. If this chat has GitHub tools from a connector, you send the change with them ("How the change is sent" and step 10 of SKILL.md). Otherwise you use the hand-over: you give the contributor the files as one ZIP file and guide each click while they upload it on github.com.

The rules in "How you work with the contributor" in SKILL.md still apply. Talk about the change, not about Git: never mention branches, the base, commits, stacking, who made a commit or any other pull request, except the exact labels the contributor clicks on github.com. Make every technical choice yourself; the pull request always goes into `develop`. The links in SKILL.md and in [new-skill.md](new-skill.md) point to repository files. Read those files in your copy of the repository, not through the links.

## 1. Get the repository files

Skip this section in the Code tab: the session's folder holds the repository.

You need the current repository to follow its contract. If you already cloned it to find this guide (README, "Skill builder"), use that clone. Otherwise, in your sandbox, run `git clone --depth 1 https://github.com/theapotheosisgroup/tag-skills`. Reading it changes nothing on GitHub.

If the clone is refused (a Team or Enterprise plan can block github.com), say in plain words: "This chat cannot reach GitHub, so I cannot read the skill library myself." If you are following this guide only from the clone, stop there and ask the contributor to add the skill builder from the repository link instead (CONTRIBUTING, "Contributing without Git"). With the guide uploaded, ask the contributor to:

1. Open <https://github.com/theapotheosisgroup/tag-skills>.
2. Click **Code**, then **Download ZIP**.
3. Attach the ZIP file to this chat.

If you have no sandbox at all, stop. Tell the contributor to turn on code execution (**Settings**, **Capabilities**, **Code execution and file creation**; some layouts call it **Create and edit files**) and to start a new chat. Without it you cannot make the files safely.

Then always ask, whatever the clone or its commits show: "Do you have a GitHub account? You need one at the end, to send the change." If not, say that a free account is enough, and that they can make it now or at the end. Then find how the change will be sent ("How the change is sent" in SKILL.md), and tell them in one sentence.

Done when you can read `CONTRIBUTING.md`, `docs/integration/capabilities.json` and every file the change touches, from the `develop` branch.

## 2. Understand the change and agree the human points

Follow steps 2 and 3 of SKILL.md, with their save points. Write no file before the contributor agrees with your summary and with the human points.

## 3. Write the files

Write the change as SKILL.md step 5 describes, with [new-skill.md](new-skill.md) for a new skill. Every human point goes in the procedure, in "When something is missing or wrong" and in `review`. For each file you change, start from its current text in your copy, so nothing else in it changes. Then try the skill once and confirm every section, as in SKILL.md steps 6 and 7.

Then make the generated and formatted parts right. First try the repository's own checks, because they are what CI runs:

```bash
npm ci --engine-strict=false
npm install --no-save --engine-strict=false node@"$(cat .nvmrc)"
npm run format
npm run catalog:generate
npm run format:check && npm run lint && npm run typecheck && npm test && npm run test:smoke
```

The second command takes the Node version the repository needs from the package registry, so the checks run on it. npm may report a vulnerability after it; ignore that message, because CI scans the dependencies. In a copy that is not a Git clone, `tests/install-profile.test.js` fails with "not a git repository"; ignore that one failure. Fix every other failure before you go on, by the rules of SKILL.md step 8.

If you cannot install packages, do this by hand instead, and tell the contributor that the checks will first run on the pull request:

- **catalog.json.** Update the changed skill's entry, or add the new one in name order, and the profile lists. Copy the field rules from `scripts/lib/catalog.js`. A skill's `contentHash` is `sha256:` and the SHA-256 of one line per file in the skill folder, sorted by path: `<path>\0<sha256 of the file>\n` (from `scripts/lib/hash.js`). Compute it with a script over the exact bytes of the files you hand over. Compute it again after every later change to a file in the skill folder.
- **JSON files** use two-space indentation. Write every object with one field per line. Write a list of plain values on one line when the whole line has at most 120 characters, otherwise one value per line. Check the line lengths with a command; never count by eye. In a `.js` file, break any line longer than 120 characters the way the lines around it are broken.
- **Markdown** files need a blank line around headings, lists, tables and code blocks.
- Run `node --test tests/selection/selection.test.js`. It needs no packages. Every case must pass.

Done when every file is written in full, the contributor has confirmed every section, and the checks pass or you have told the contributor which ones could not run.

## 4. Hand over the files

Read sections 4 to 6 only on the hand-over route. With GitHub tools, send the change as SKILL.md steps 9 to 11 describe.

Make one ZIP file named `tag-skills-change.zip`. It holds only the new and changed files. Each file sits at its repository path, inside one folder named `tag-skills-change`, for example `tag-skills-change/skills/finance/finance-month-end-accruals/SKILL.md`. Give the contributor the ZIP file. In the Code tab, save it in their Downloads folder and tell them its full path.

List the files in a table: path, new or changed, and what changed. Say how many files there are.

Write the pull request title and description as SKILL.md step 9 describes, and give them to the contributor as text to copy.

If the contributor has no GitHub account and does not want one, tell them to send the ZIP file, the title and the description to their TAG contact. Stop there.

## 5. Guide the contributor on github.com

Give one instruction at a time and wait for "done". Say first that the repository is public: anyone can read the pull request.

1. Save the ZIP file and extract it (Windows: right-click it, then **Extract All**; Mac: double-click it). You get a folder named `tag-skills-change`.
2. Open <https://github.com/theapotheosisgroup/tag-skills> and sign in. If you have no GitHub account, create a free one and confirm the email that GitHub sends.
3. Click **Add file**, then **Upload files**. If there is no **Upload files**, or GitHub says you cannot change this repository, click **Fork** at the top of the page, then **Create fork**. A fork is your own copy of the repository. If you already have a fork, open it and click **Sync fork**, then **Update branch**, if GitHub shows them. Then click **Add file** and **Upload files** in your fork.
4. Open the folder `tag-skills-change`. Select everything inside it, not the folder itself. Drag it onto the upload area in the browser. Wait until GitHub lists the files, then tell me how many it lists.
5. Under **Commit changes**, paste the title I gave you. Choose **Create a new branch for this commit and start a pull request**. Name the branch `contribute/<short-name>`. Click **Propose changes**.
6. GitHub opens **Open a pull request**. Look at the line at the top: the base must be `theapotheosisgroup/tag-skills` and `develop`. If it shows something else, tell me what it shows. Paste the title and the description. Click **Create pull request**.
7. Click **Files changed**, and tell me the number of files and the first path. Then copy the address of the page and give it to me.

Check the contributor's answers. The file count must equal your table, in instructions 4 and 7. No path may start with `tag-skills-change/`; if one does, the contributor dragged the folder itself, so guide them to upload the files again as in section 6.

Tell the contributor never to click **Merge pull request**, even when GitHub shows it. The code owner merges.

Done when the contributor gives you the pull request link and the file count is right.

## 6. Fix what CI finds

The checks run on the pull request. For a contributor's first change from a fork, GitHub does not start them until the code owner approves the run. If the pull request shows no check after a few minutes, say that this is normal, and ask the contributor to write this comment on the pull request: "This is my first change here. Please approve the checks." Then they wait for the code owner.

When the checks have finished, ask the contributor to scroll to the list of checks at the bottom of the **Conversation** tab. For each check with a red cross, they click its name, copy the red lines and about 20 lines above them, and paste them here. A screenshot also works. A red `ticket-link` check is expected: the code owner clears it by linking a ticket or adding the `no-ticket` label, so leave it alone.

For each error, explain it in one sentence and fix the files. Hand over only the changed files again, as a new ZIP file. The contributor opens their pull request on github.com and clicks the name `contribute/<short-name>` after **from**. Then they upload the new ZIP's content as in instructions 3 and 4 and choose **Commit directly to the `contribute/<short-name>` branch**. The checks then run again.

If the same check fails twice after a fix, or a check fails for a reason the files cannot fix, stop. Ask the contributor to write a comment on the pull request that asks the code owner for help.
