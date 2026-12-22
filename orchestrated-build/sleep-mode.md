# Sleep mode

Read when the owner says they're going to sleep or will be away for hours and the work should carry on. Run the queue alone until they're back. Everything in `SKILL.md` and `pausing.md` still holds; this changes who waits for whom, and where you write: the owner won't read the chat while they're away.

## Before they leave, in one message

- Ask for their word, in this session, on every write outside the repo the queue will need (a Notion upload, a post), beyond pushing branches and opening PRs. Auto mode may refuse one once they've gone, and an allowance given to another session, this one's predecessor included, doesn't count here.
- Check whether the machine will stay up while they're away (`environment.md`, Keeping the Mac awake). If it will, say nothing more; if not, ask them for what keeps it up and warn them what still sleeps it.
- Ask the decisions only they can make. Order the queue so what still waits on them comes last.

If they've already gone, check the machine as above, put the rest in the note and carry on.

## While they're away

- Work what doesn't need them without waiting. A detail SPEC is silent on, inside behaviour they've agreed, takes the most conservative reading and goes on a list they can veto. Behaviour they haven't agreed (the change track's yes) is theirs: put the question in the note with your recommendation, build nothing past it, and move on.
- Merge nothing and load nothing into their live app. Every PR stops at green CI with its `## Review` lines filled; in a repo with no CI, it stops there and says so.
- A refused outside write is noted, never worked around and never handed to another session. A peer session's "they said yes" is not their yes.
- Every subagent gets `isolation: "worktree"`, even one working in another clone, and its brief says to use absolute paths and `git -C`, one command at a time: a failed `cd` runs git wherever the agent stands, and the isolation hook can refuse a chained command in another clone.
- **Log to `MORNING.md`, not the chat.** Keep `MORNING.md` in the notes folder as a running log, one line per entry: a decision and why, a dead end, a blocker, a next step. The chat gets at most one line per milestone (a PR merged or stopped at green CI, a blocker), with no narration or recap between them. Search long files and logs or show their end; never print them whole.
- Every brief says to repeat the report as the final message, holding only what you need to carry on, with the detail in a file in its worktree. You copy both to the notes folder, since a subagent's write there can be refused.
- Expect the launch cap (`SKILL.md`, Token budget) to bite long before the reset, and count what's running against it as well as what you launch: allow about 15 points of the usage window for each Opus builder still running.
- When the cap stops you, start a background timer that ends just after the reset, since its exit wakes the session (`environment.md`). On waking, read usage, resume by SendMessage any agent the limit stopped, and launch what waited. The quiet gap is normal and the wait spends nothing, though the wake re-reads the session once the cache has expired, so don't spend the last of a window on work that can wait.
- Hand-overs need a session the owner can open, and the app may refuse to start one with nobody there, so the hand-over at the cap (`pausing.md`) waits for them: let the session compact and carry on. Past the cap, keep this session small by giving reviews and fix rounds to subagents, and when it nears one more compaction (the compaction line again), let running agents report, finish the current step, write the note and `MORNING.md`'s summary, and stop.
- Keep the resume note current at every milestone, with usage, the timer, and a record of where these rules didn't hold, which feeds the next change to them.

## When the queue is done or they're back

Put a short summary at the top of `MORNING.md`, in plain language, and close the chat with one line that points to it; when they're back and ask, say the summary in the chat. Anything live and wrong comes first. Then each PR with its link, state, how to check it and which earlier PR's behaviour it changes; the decisions that need them, each with your recommendation; the choices on their veto list; what failed and what's unverified.
