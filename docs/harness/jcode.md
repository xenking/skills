# mattpocock/skills in jcode

These skills use Claude Code names. In jcode, read this file once per session, then map each name with the tables below. `<matt>` is `~/.jcode/mattpocock`. Skills are installed flat into `~/.jcode/skills/<name>`, so `/name` and `skill_manage` both resolve them. If a Claude Code feature has no row, drop it and say so.

## Tools

| Skill text | jcode |
| --- | --- |
| "call the Skill tool with X", `/X` | `skill_manage` with `action: "load"`, `name: "X"`. For a skill the catalog hides (`disable-model-invocation`), `read` `~/.jcode/skills/X/SKILL.md` and follow it. |
| "Always call the Skill tool twice, for A and B" | Load both, then run them as one session. |
| `AskUserQuestion`, "ask the user", "confirm with the user" | `ask`. One question per card for an interview. Mark the recommended option `(Recommended)`. Use `action: "open"` when work can continue while the user decides. |
| A todo list, `TodoWrite` | `todo`. One item per ticket or phase. |
| subagent, "spin up a subagent", background agent | `swarm` with `action: "spawn"`. `label` names the lane, `prompt` carries the full brief, `profile` picks the role (see Workers). Drain with `action: "await_members"`. Workers already run in the background. |
| `/clear` | Start a fresh session. Write `/handoff` first when the next session needs this one's state. |
| `/compact` | `/compact`, at a phase boundary only. |
| Plan mode | Say the plan, put it in `todo`, then proceed. |
| "session log", transcript | `session_search`, or `~/.jcode/sessions/session_*.json`. |

## Workers

Pass `profile` on every spawn. Workers do not inherit this session's skills or context, so the brief carries the ticket text, the spec path and the absolute SKILL.md paths to read.

| Skill role | `profile` | Isolation |
| --- | --- | --- |
| Implementer subagent (`implement-spec`), prototype builder | `task` | `worktree` |
| Research subagent (`wayfinder`, `research`) | `research` when it writes a report file, else `scout` | `read-only` for `scout` |
| Reviewer (`code-review` axes), merger checks | `reviewer` | `read-only` |
| Exploration | `scout` | `read-only` |

`implement-spec` worktrees: one per ticket, off the integration branch. Never two workers in one checkout. A worker cannot ask the user. It reports back and the coordinator asks.

## Paths

| Skill text | jcode |
| --- | --- |
| `CLAUDE.md` | `AGENTS.md` (repo), `~/AGENTS.md` (global). |
| `.claude/skills/`, `~/.claude/skills/` | `.jcode/skills/`, `~/.jcode/skills/`. |
| `.claude/settings.json` hooks | `~/.jcode/config.toml` `[hooks]`. `git-guardrails-claude-code` is already ported as `~/.jcode/hooks/git-guardrails`. |
| `docs/agents/*.md`, `GLOSSARY.md`, `docs/adr/`, `.scratch/` | Unchanged. They live in the project repo. |
| `npx skills add mattpocock/skills` | Not used. `~/.jcode/bin/sync-mattpocock-skills --pull` installs everything. |

## Git

`AGENTS.md` decides what may be committed, pushed or merged. Where a skill says "commit", "push the branch" or "open a PR", do it only as far as `AGENTS.md` and the git-guardrails hook allow, and ask through `ask` for the rest. A worker that hits a blocked push reports back.

## Suggesting a skill

`matt-mode` (`~/.jcode/skills/matt-mode/SKILL.md`) holds the rules for when to start a skill unasked and when to offer it through `ask`.
