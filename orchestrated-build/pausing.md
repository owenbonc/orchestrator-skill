# Pausing and picking up

Read before you hand over, pause or pick up from a note, and when a session nears or comes back from a compaction. `SKILL.md`'s resume-note rule applies throughout.

## When to hand over, and when to compact

In Phases 0–6 (`phases.md`) an orchestrator session covers one stage of a part: **Decide** (grilling, SPEC, briefs), **Build** (launching builders and merging their branches) or **Ship** (review, fixes, PR, merge). It hands over at the end of its stage, and the next stage starts in a new session from the note, never in the same conversation.

Within a stage, and on the change, bug and queue tracks, which have no stages, a session that fills up compacts instead of handing over. Claude Code summarizes it in place at about 400k tokens (`environment.md`); the compaction hooks (`templates/compact-hooks.mjs`, wired in `phases.md` Phase 2) tell the summary what to keep and put the note's live sections back after it; and the session carries on, its builders still reporting to it. A long session works worse at length, the reason that holds even when usage looks fine, and second it re-reads its whole history on every turn, which spends the owner's plan (caching makes that cheaper than it sounds). Compaction answers both as a hand-over does, without a cold start or the stranded reports a hand-over risks. Its risk is a summary that drops what the next step needs, which the rules below guard against.

The lines below are token counts whatever the model's window, because what wears a session down is how much it holds. **The compaction line** sits about 60k tokens below where Claude Code compacts: about 340k at the default 400k (`environment.md`). When Owen sets another point, AGENTS.md records it as `Compaction: <tokens>`, and the line moves with it. **The cap** is how many compactions a session takes before it hands over: 2 unless the note's Standing rules say otherwise. These conditions keep quality first:

- **Measure it.** Check context at each resume-note update (`environment.md`, Context and usage). Where the session can't read it, estimate it, give the estimate in the status line at each milestone, and lean toward bringing the note up to date early, since the lines do nothing in a session that can't check them.
- **Before a compaction.** Past the compaction line, compaction is near: bring the note up to date now, so it passes the note test without this conversation, with its Step in progress written out: for a bug the repro, the hypotheses ruled out and the current suspect; for a design discussion the options and where Owen was leaning. A partial diagnosis fits in a note only once someone writes it, and a summary that drops it throws the work away.
- **After a compaction.** The hook says how many times this session has compacted and puts back the note's live sections. Take the note's decisions as settled, check the summary's state against git as in Pick up step 2, invoke the skill again if its rules are gone, and carry on. Record in the note's Compactions table what the compaction lost (a decision re-asked, a rule broken, state rebuilt wrong), or that it lost nothing.
- **Without the hooks** (a repo not yet adopted, a hackathon), nothing counts for you or puts the note back. When a conversation opens with a summary of an earlier one, it has compacted: add a row to the Compactions table, which is then the count, and read the note's live sections (Step in progress, In flight, Next, Owner decisions) before acting.
- **Hand over at the cap.** Once a session has compacted as many times as the cap, it hands over at the next milestone, and at once if it reaches the compaction line again first, finishing or backing out of the current step as in Pause safely. Summaries of summaries lose more each time; the cap moves only on the Compactions table's evidence (`SKILL.md`, the retro). At a cap of 0 the session never compacts: it hands over at the compaction line instead.
- **The note test.** Hand over only when a fresh session could carry on from the note and SPEC alone. When the next step depends on what the note can't hold (a bug half-diagnosed, a design discussion with the owner under way, a question being asked), finish that step, write its result down, then hand over.
- **Running builders.** Builders are this session's background subagents (`phases.md` Phase 3), so their reports come back only to the session that launched them. A compaction keeps that session, so their reports keep arriving; record each builder's agent id in the note's In flight table, so the note can name it after the summary. A hand-over is different: while any builder is running, hand over only once all have reported, or once each one's brief has it write its report to a file the resume note names and the note's In flight table records its worktree and branch. At a hand-over the compaction line forces, first have each running builder write its report to a file the note names (SendMessage, as in Pause safely), so the hand-over never strands their work. Launching an agent is a milestone for the note, not a point to hand over. After a hand-over the predecessor stays idle: the successor watches the report files itself, and the predecessor acts only to resume one of its own builders, since every relay re-reads its whole history.
- **When the app can't open a session** (`environment.md`, Sessions), ask the owner in one line to start one before launching builders; never launch them from a session due to hand over.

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
