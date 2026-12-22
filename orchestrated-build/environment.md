# Environment

What the rules rely on from the Claude desktop app, Claude Code, the plan and the machine. The rules in `SKILL.md`, `phases.md`, `pausing.md` and `sleep-mode.md` say what they need; this file says how to get it. When any of these changes, change this file and check the rules that point here.

## Context and usage

- **Reading them.** `get_usage`, one of the desktop app's session tools, reports the session's context and the plan's usage. The terminal CLI and cloud sessions lack it: estimate context from the turn count and the size of what you have read.
- **Windows.** Current Opus, Sonnet and Haiku models have 1M-token windows. The skill's context lines are token counts, not shares of a window.
- **Compaction.** Claude Code summarizes a session in place once it holds about 400k tokens, the default since version 2.1.334 (rolled out progressively). `/autocompact` shows or changes it, as does the "Auto-compact window" row in `/config`; cloud sessions use `CLAUDE_CODE_AUTO_COMPACT_WINDOW`. Owen can also run `/compact` with instructions on what to keep.
- **Compaction hooks.** A `PreCompact` hook's stdout becomes instructions for the summary, and its exit 2 blocks the compaction. A `SessionStart` hook with the `compact` matcher runs after it, and its stdout joins the context, but output past 10,000 characters is saved to a file with only a 2,000-character preview shown. Hooks also fire inside subagents, whose input then carries an `agent_id`.
- **The usage window.** The plan's usage resets on a 5-hour window, and reaching its limit stops every running agent mid-step. A background timer's exit wakes a waiting session, so a timer that ends just after the reset resumes the work.
- **The prompt cache.** A session's prompt cache lasts about an hour; a turn after it expires reads the history back at full price.
- **Effort.** Opus, Sonnet and Haiku all default to `medium` in Claude Code. A subagent launched without an effort runs at the session's level when it shares the session's model, and at its own model's default otherwise.
- **Agent tokens.** A subagent's completion notice reports its `subagent_tokens`.

## Sessions

- The desktop app opens a new session through Remote Control, shown as a card. With no card, the app can't open one, and it may refuse to with nobody there.
- A background subagent reports only to the session that launched it.

## Tools

- **Connectors**: turned off and on with the `ccd_connectors` tools.
- **claude.ai uploads**: `ListSkills` shows whether a skill has a copy there, which sessions list as `<skill>:<skill>` beside the installed one. `SavePlugin` replaces it once Owen confirms: give it a folder holding `.claude-plugin/plugin.json`, with the name unchanged, and the skill under `skills/<skill>/`. The app's cached copy on the Mac can lag behind the upload.
- **PRs**: bound to the session with the `ccd_pr` tools, which also offer Auto-fix.

## Keeping the Mac awake

- `pmset -g` shows whether it sleeps. With `SleepDisabled 1` it stays up, lid closed included. With 0, `caffeinate -i -t <seconds>` keeps it up, but a closed lid still sleeps it.
- The app's keep-awake setting holds only while a session is working, so a wait on a timer can outlast it, and `request_keep_awake` may be refused.
