# Where automations are kept

Use this in Step 1 if you can read files on the user's computer and can't list their automations another way. It covers the common places, so you can check for automations made in a different AI app from the one you are in.

These locations were noted on a Mac in November 2026. Apps move things and other operating systems differ, so treat them as places to look, not proof. If a location isn't there, say in the report that you couldn't check that kind, and don't conclude that the user has none.

| Kind | Instructions | Schedule and past runs |
|---|---|---|
| Claude desktop scheduled tasks | `~/.claude/scheduled-tasks/<task id>/SKILL.md` | Use your app's own list of scheduled tasks and runs, if it gives you one |
| Claude Cowork automations | The `Scheduled` folder inside the Cowork files folder. Its path is the `coworkUserFilesPath` setting in `~/Library/Application Support/Claude/claude_desktop_config.json` | `scheduled-tasks.json`, under `~/Library/Application Support/Claude/local-agent-mode-sessions/` |
| OpenAI Codex automations | `~/.codex/automations/<id>/automation.toml` | The schedule is the `rrule` in the same file. `memory.md` in the same folder holds notes from past runs |
| Claude Code cloud routines | Not kept on the computer. List them with your agent's own tool for cloud routines | Same place |
| ChatGPT tasks | Not kept on the computer. Ask the user to paste the task in | Ask the user |

Things an automation often points to:

- **Skills:** `~/.claude/skills/<name>/SKILL.md` or `~/.codex/skills/<name>/SKILL.md`. Skills can also come from a plugin or the user's account.
- **Agent memory:** Claude Code keeps memory files under `~/.claude/projects/`.

If the user's words don't match any task's name, search the text inside the scheduled task folders as well, because one task can run several jobs.

Only read these files. Open the ones you need for the automation the user named. Settings files can hold private details, so take only the setting you came for and don't repeat the rest.
