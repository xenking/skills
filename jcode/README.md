# mattpocock/skills in jcode

Upstream: https://github.com/mattpocock/skills. Fork: xenking/skills, branch `jcode`, checkout `~/.jcode/mattpocock`.
Each installed skill dir has `.mattpocock-upstream` (commit + name).

## What the branch adds

- `docs/harness/jcode.md`: maps Claude Code's Skill tool, AskUserQuestion, subagents, `/clear` and paths to jcode `skill_manage`, `ask`, `swarm`, `todo`. Every installed SKILL.md gets a pointer line to it. Upstream skill text stays as written, so merges stay clean.
- `skills/jcode/matt-mode`: the session mode. It routes work through the flow states, starts the cheap skills unasked and offers the heavy ones through `ask`.
- `skills/jcode/resolving-merge-conflicts`: removed upstream, kept here.
- `skills/engineering/tdd/SKILL.md`: a `Limits` section (no user, unknown interface, bug fixes, refactors).
- `skills/engineering/diagnosing-bugs`: rewritten as a compact core, with the loop catalogue moved to `references/feedback-loops.md`. Expect merge conflicts here when upstream edits the skill. Re-apply the split, do not revert.

## What gets installed

All of `engineering`, `productivity`, `in-progress` and `jcode`, plus misc `setup-pre-commit` and `migrate-to-shoehorn`. Skipped: `claude-handoff` (needs `claude --bg`), `scaffold-exercises` (Matt's course repo), `git-guardrails-claude-code` (already ported as `~/.jcode/hooks/git-guardrails`). `agents/openai.yaml` files are dropped.

## Start

`/matt-mode <task>`, or pin `matt-mode` in the mode picker. `/ask-matt` to pick a skill by hand.

## Re-sync

`~/.jcode/bin/sync-mattpocock-skills --pull` merges upstream main into `jcode` and recopies. It is idempotent. Then run `skill_manage reload_all`. launchd runs it daily (`com.xenking.mattpocock-sync`, 09:27) with `--pull --push --notify`. A merge conflict exits 2, installs nothing and is logged to `~/.jcode/logs/mattpocock-sync.log`.

`~/.jcode/bin/sync-mattpocock-skills` must stay byte-identical to `jcode/sync-mattpocock-skills` here. Tests: `bash jcode/sync-mattpocock-skills.test`.
