# Pausing and picking up

Read before you hand over, pause or pick up from a note. `SKILL.md`'s resume-note rule and its two token lines (about 280k and 340k) apply throughout.

## When to hand over

In Phases 0–6 (`phases.md`) an orchestrator session covers one stage of a part: **Decide** (grilling, SPEC, briefs), **Build** (launching builders and merging their branches) or **Ship** (review, fixes, PR, merge). It hands over at the end of its stage, and before that at the next milestone once its context passes about 280k tokens, because a long session works worse at length, the reason that holds even when usage looks fine, and second because it re-reads its whole history on every turn, which spends the owner's plan (caching makes that cheaper than it sounds). The change, bug and queue tracks have no stages: each runs in one session under the 280k and 340k rules alone (a queue's coordinator also by its own rule in `SKILL.md`'s Queue), since splitting a one-file fix into three sessions costs more than it saves.

The lines are token counts whatever the model's window, because what wears a session down is how much it holds. Both sit below the point where Claude Code compacts a session (`environment.md`), so a session hands over before it compacts. These conditions keep quality first:

- **Measure it.** Check context at each resume-note update (`environment.md`, Context and usage). Where the session can't read it, estimate it, give the estimate in the status line at each milestone, and lean toward handing over early, since the thresholds do nothing in a session that can't check them.
- **The note test.** Hand over only when a fresh session could carry on from the note and SPEC alone. When the next step depends on what the note can't hold (a bug half-diagnosed, a design discussion with the owner under way, a question being asked), finish that step, write its result down, then hand over.
- **Running builders.** Builders are this session's background subagents (`phases.md` Phase 3), so their reports come back only to the session that launched them: while any is running, hand over only once all have reported, or once each one's brief has it write its report to a file the resume note names and the note's In flight table records its worktree and branch. Launching an agent is a milestone for the note, not a point to hand over, or a Build session past 280k would hand over right after launching and its builders' reports would reach no one. After the hand-over the predecessor stays idle: the successor watches the report files itself, and the predecessor acts only to resume one of its own builders, since every relay re-reads its whole history.
- **The ceiling.** At about 340k tokens, hand over at once, finishing or backing out of the current step as in Pause safely, but first write what is known into the note's Step in progress: for a bug the repro, the hypotheses ruled out and the current suspect; for a design discussion the options and where Owen was leaning. With builders still running, first have each write its report to a file the note names (SendMessage, as in Pause safely), so the ceiling never strands their work. A partial diagnosis fits in a note only once someone writes it, and backing out without it throws the work away.
- **When the app can't open a session** (`environment.md`, Sessions), ask the owner in one line to start one before launching builders; never launch them from a session past 280k.

The next stage starts in a new session from the note, never in the same conversation.

## Pause safely

Before the limit, not at it, when usage or context runs low or the owner says to stop soon:

1. Finish the current step or back out of it, and start nothing new.
2. Ask each running agent to commit its finished work and write a progress section into its report (done, in progress with what's left, not started).
3. Commit your own uncommitted edits; a broken tree goes in a `wip:` commit that says so in one line. Push nothing new just to pause.
4. Bring the resume note up to date, then tell the owner where it is and the first step on resume.

## Pick up from a note

1. Read the note and every file it names.
2. Rebuild the state from git and GitHub, not memory: `git worktree list`, each branch's log and status, open PRs and their CI.
3. Take the note's decisions as settled; treat its "done" claims as claims until you check them on the real artifact.
4. Resume at its next step, and redo nothing that finished.
