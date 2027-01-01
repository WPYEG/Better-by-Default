# Agent instructions

Read [README.md](README.md) first, from "How the plugin is built" through
"Spelling". It sets the checks to run, what has to move together, and the
testing process. This file adds the house rules for agents and how to write a
pull request description.

## House rules

- **Open pull requests; never merge them.** Dan reviews and merges every pull
  request, even one he has said "go" on. Hand him the link.
- **Never tag or publish.** Don't push a tag or publish a GitHub release.
  Prepare the release in a pull request, and Dan does the rest.
- **CI must pass.** Never skip, weaken or delete a check or a test to get a
  green run. Run `composer test`, `composer lint` and `composer verify:dist`
  before you push, and `composer verify:deck` when the workshop changes.
- **Move the artifacts with their source.** A change under `plugin/` needs
  `composer build`, so `dist/sane-defaults.zip` matches. A change to a setting
  reaches the reference doc, both workshop scripts and the deck; `composer test`
  says which one you missed.
- **If you built the change, don't touch what grades it.** Tester probes in
  `docs/review/probes/`, lab scripts, lab results and test expectations belong
  to the tester. Don't edit them, not even to sync them, and don't ask for an
  exception. Wait for the tester's commit and rebase onto it. If you think a
  probe is wrong, mark it DISPUTED with your reason in the evidence record, and
  Dan decides.
- **Keep secrets out.** Never print, commit or paste a secret or token.
- **Write Canadian.** Prose, comments and on-screen strings use Canadian
  spelling, with `-ize` endings. Identifiers and proper nouns never change.
- **Say where a fix came from.** Many changes here are ports from
  [Keel](https://github.com/newlocalmedia/Keel). Name the Keel pull request in
  the title or description.

## Pull request descriptions

Write the description for a busy human reviewer.

- Keep the whole description under 200 words.
- Describe behaviour, not files. Don't list changed files or restate the diff.
- No introduction, no closing summary, no praise for the change.
- Name the risk tier, as the testing process asks.
- Under "Verification", give the exact commands you ran and their results. If
  something wasn't tested, say so plainly. Never claim a check passed unless
  you ran it in this session.
- For a bug fix, show how the bug was reproduced before the fix.
- Put long logs, transcripts, or review notes in a pull request comment or a
  collapsed `<details>` block, not in the description.
