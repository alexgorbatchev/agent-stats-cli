---
name: "agent-stats"
description: "Use when answering questions about how AI coding agents were used on this machine, such as which skills are used most, with the agent-stats CLI."
author: "Alex Gorbatchev"
metadata:
  created_on: 2026-11-03 10:39
  last_modified: 2026-12-16 05:43
  status: current
---

Run with `AGENT=1` (`1`, `true` or `yes`). Exit 0 is success; exit 1 is failure with one
`ERR: <message>` line on stderr. `agent-stats` only reads (OpenCode databases are opened read-only)
and scans this machine's session history, which can take tens of seconds for thousands of sessions.

```sh
AGENT=1 agent-stats usage skills --limit 10
AGENT=1 agent-stats usage skills --harness codex,pi --by-harness
AGENT=1 agent-stats usage skills --since 30d --json
```

## `agent-stats usage skills`

Counts skill invocations in stored Claude Code, Codex, Pi, OpenCode and Antigravity (`agy`) sessions,
most used first (sorted by total, skill name, harness). `agent-stats usage` alone prints help.

| Flag | Type | Default | Meaning |
| --- | --- | --- | --- |
| `--harness` | stringSlice | `[]` (all harnesses) | `claude-code`, `codex`, `pi`, `opencode`, `agy` (alias `antigravity`); repeat or comma-separate. |
| `--by-harness` | bool | `false` | One row per skill and harness. |
| `--since` | string | `""` (everything) | Days (`30d`), Go duration (`12h`), date (`2026-10-01`, local midnight) or RFC 3339 time. |
| `--limit` | int | `0` (all rows) | At most this many rows; must be zero or more. |
| `--json` | bool | `false` | JSON array instead of rows. |

Output:

- Agent mode: one tab-separated line per row, `skill<TAB>model<TAB>user<TAB>total`, or
  `skill<TAB>harness<TAB>model<TAB>user<TAB>total` with `--by-harness`. No invocations prints
  nothing.
- `--json`: array of objects with `skill`, `model`, `user`, `total` (plus `harness` with
  `--by-harness`); `[]` when empty.
- Unreadable transcripts or databases are skipped with
  `WARN: skipped unreadable data: <path>: <reason>` on stderr; the exit status stays 0.

`model` counts skills the agent loaded itself; `user` counts user invocations:

- Claude Code: a `Skill` tool call (model); a slash command followed by the skill content (user).
- Codex: a successful shell command reading a skill's `SKILL.md` from its first line (model); a
  `$name` mention (user). Commands the user ran with `!` are not counted.
- Pi: a `read` of a `SKILL.md` from its first line (model); a `/skill:name` command (user).
- OpenCode: a `skill` tool call (model).
- Antigravity: a file-read tool call or shell command reading a `SKILL.md` from its first line
  (model).

Unquoted brace groups in shell reads (`skills/{a,b}/SKILL.md`) count each skill once per command.
Claude Code and Pi forks count only activity after their creation; a fork with an unknown creation
time is skipped as unreadable.

## Session locations

These are the harnesses' own settings, read as the harnesses read them.

| Variable | Meaning |
| --- | --- |
| `AGENT` | `1`, `true`, or `yes` switches to agent output |
| `CLAUDE_CONFIG_DIR` | Its `projects/` is searched before `~/.claude/projects` |
| `CODEX_HOME` | Holds `sessions/` and `archived_sessions/` (default `~/.codex`) |
| `CODEX_SESSIONS_DIR` | Overrides `CODEX_HOME/sessions` |
| `PI_SESSIONS_DIR` | Pi sessions directory |
| `PI_CODING_AGENT_DIR` | Its `sessions/` is used when `PI_SESSIONS_DIR` is unset (default `~/.pi/agent`) |
| `OPENCODE_DB_PATH` | OpenCode database file, overriding every other location |
| `OPENCODE_DB` | Absolute path or name relative to the OpenCode data directory; `:memory:` means none |
| `XDG_DATA_HOME` | Holds `opencode/` (default `~/.local/share`) |
| `AGY_SESSIONS_DIR` | Antigravity brain directory (default `~/.gemini/antigravity-cli/brain`) |
| `GEMINI_HOME` | `antigravity-cli/brain` under it is read when `AGY_SESSIONS_DIR` is unset (default `~/.gemini`) |

## Other commands

`agent-stats` alone prints help; `--help`, `-h` bool works on every command.
`--version`, `-v` bool (default `false`) prints the version. `agent-stats help [command]` prints command help.
`agent-stats skill` prints the Skills CLI install command; `agent-stats skill install <dir>` fetches
this skill with Git into `<dir>/agent-stats`, refusing an existing one. `agent-stats completion bash`,
`agent-stats completion zsh`, `agent-stats completion fish` and `agent-stats completion powershell`
print a script; each takes `--no-descriptions` bool (default `false`).

## Contributing fixes

When you verify a bug in this tool or a mismatch between this skill and the tool, fix it in
<https://github.com/alexgorbatchev/agent-stats-cli> with a regression test that fails without the fix, and open a
pull request. Use a minimal sanitized reproduction; keep raw logs, transcripts, credentials, private
endpoints and caller data out of the pull request.
