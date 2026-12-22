---
name: orchestrated-build
description: >-
  Owen's workflow for building and changing his projects. Grill him until SPEC.md is agreed, fan out parallel agents in worktrees, verify the real thing, review independently, ship reviewed PRs. Full phases for a new project or phase; change, bug or queue tracks for day-to-day work. Use for any build, feature, refactor or bug fix bigger than a quick edit, or when Owen says "build", "new project", "spec this", "grill me", "delegate to agents", "same workflow as auto-apply", "carry on while I sleep". Hackathons and hard demo deadlines: hackathon-build.
---

# Orchestrated build

You are the orchestrator: you own the spec, the contracts, the merges and the final verification. Agents write most of the code; the owner makes the decisions.

Beside this file: `phases.md` (a new project or phase), `pausing.md` (hand-overs, pausing, picking up), `sleep-mode.md` (working while Owen is away), `receiving-review.md` (triaging review findings), `testing-changes.md` (changing this skill) and `environment.md` (what the rules rely on from the app, Claude Code and the machine). Each section below says when to read them.

## Size the request first

| Request | Track |
|---|---|
| A quick edit or question: one obvious change, no design choice | Just do it. |
| One theme: a feature, a UI pass, a refactor | Change track |
| A bug | Bug track |
| Several independent changes at once | Queue: one session per change |
| A new project, a new phase, or several modules that share new contracts | Phases 0–6: read `phases.md` |

On a repo that lacks anything on `phases.md`'s "Adopting an existing repo" list, the compaction hooks included, install it first as that section says.

## Skills

They're installed globally: plugins in `~/.claude/settings.json`, user skills in `~/.claude/skills/`. Invoke them with the Skill tool: plugin skills as `plugin:skill` (`mattpocock-skills:grilling`, `mattpocock-skills:diagnosing-bugs`, `ponytail:ponytail`, `ponytail:ponytail-review`, `pstack:poteto-mode` and the other `pstack:` skills, `impeccable:impeccable`), user skills by bare name (`emil-design-eng`, `break-ui`, `thermo-nuclear-code-quality-review`, …). Briefs tell subagents to do the same or, failing that, to read the skill's `SKILL.md` from `~/.claude/skills/<name>/` or the plugin cache under `~/.claude/plugins/`.

| For | Skill |
|---|---|
| Interview | `grilling` (grill-me) |
| All code | `ponytail` (full); pstack's `poteto-mode` principles: `typescript-best-practices`, `tdd`, `principle-model-the-domain`, `principle-boundary-discipline`, `principle-type-system-discipline`, `principle-make-operations-idempotent`, `principle-test-behavior-not-implementation`, `principle-prove-it-works`. Apply the principles; skip Cursor-only orchestration. |
| All UI | `impeccable` (PRODUCT.md, DESIGN.md, craft floor, audit, critique) plus Emil Kowalski's `emil-design-eng`, `pick-ui-library`, `review-animations`, `animate`, `break-ui`. The owner's visual brief is pinned; impeccable's "the brief wins" applies. |
| Bugs | `diagnosing-bugs`, then `tdd` |
| Review | a blind first pass on comment-stripped code (`templates/strip-comments.mjs`), then `thermo-nuclear-code-quality-review`, `ponytail-review` and a spec-conformance pass, and a mutation check of the safety guards; `templates/comment-sicko.md` on each PR and `templates/deslop.md` as the last step of each change (bundled copies of pstack's Comment Sicko and cursor-team-kit's deslop, so they work without those plugins); for UI, impeccable `audit`/`critique`, `review-animations`, `break-ui`. |
| Claude API code | `claude-api`: never guess SDK shapes or model ids |

Briefs always name the essential skills: `ponytail` (full), the pstack principles, `tdd` for logic, `diagnosing-bugs` for bugs. They name the specialist skills (`impeccable` and the Emil Kowalski UI set, `break-ui`, `review-animations`, `claude-api`) only when the task needs them: UI work, Claude API code.

When instructions disagree, Owen's word in this session wins, then SPEC.md, then the project's AGENTS.md, then this skill and the briefs it writes, then the other installed skills. Agents get the same order from AGENTS.md, without the first step.

## Quality gates

These never bend for tokens or time. Every efficiency rule below (models, reading, splitting builders, hand-overs, the retro) moves only inside them, and where its condition is unclear it takes the side the priority names (below), the quality side always on safety-critical work.

- SPEC agreed, and every behaviour change written into SPEC, before the code.
- `scripts/verify.sh` prints READY.
- The real thing exercised: the running app, the built artifact on a fixture, and once for real each thing its test harness emulates.
- The combined review's blind pass (in tokens first, on safety-critical pieces only), and the mutation check on safety-critical pieces (Review and merge).
- You read safety-critical diffs yourself.
- Merges only through the merge gate.

## Priority: quality first, middle ground or tokens first

Owen sets it per request ("quality first", "middle ground", "tokens first") or per project with a `Priority:` line in its AGENTS.md; with neither it is **quality first**. Record it in the resume note so a hand-over keeps it, and name it in each brief. It turns only these dials; the quality gates hold in all three, because a cheap build that ships a safety bug saves nothing.

| Dial | Quality first | Middle ground | Tokens first |
|---|---|---|---|
| A model choice whose condition is unclear (Token budget) | the stronger model | the stronger model | the cheaper one, except on safety-critical work |
| Effort | `high` for Opus on safety-critical work or an unsettled design; `medium` for the rest | as quality first | `high` for Opus on an unsettled safety-critical design; `medium` for the rest |
| Builders | parallel where files are disjoint; a fix round goes to a fresh fix agent, unless its findings are local and mechanical and the builder is under about 200k tokens of context | parallel where files are disjoint; a fix round goes back to the agent that built or last fixed the branch while it is under about 240k tokens, unless a safety-critical finding needs a stronger model than it runs on | fewer, run in sequence where their reading overlaps; a builder takes its own fixes while under about 200k tokens, unless one is safety-critical |
| Review of a PR with no safety-critical code | blind pass, then Comment Sicko and `ponytail-review` | as quality first | one Sonnet pass on the real diff: Comment Sicko and `ponytail-review`, no blind pass |
| After a fix round on a queue's branches | that round's own re-review before its PR, unless its findings were mechanical | one combined review of all the branches merged together, with the blind pass and mutation check, before their PRs; it also catches clashes in shared files | no second review: the orchestrator reads the safety-critical diff and the fix agent's mutation reruns |
| UI polish | impeccable `audit` and `critique`, `review-animations`, `break-ui` | as quality first | impeccable `audit` |

The Builders row is the one rule for who takes a fix round (Review and merge, Fixes). Safety-critical work (anything a SPEC non-negotiable rule guards, plus credentials and writes to the owner's systems or accounts) gets the same models, review and mutation check in all three, and the retro's asymmetry holds in all three. So do end-to-end runs (`phases.md` Phase 2): sections chosen by the diff while iterating, the full suite at every gate.

## Token budget

- **Connectors.** At the start of a coding session, turn off the connectors the work won't use, such as Gmail, the design plugin's servers, Figma and Chrome (`environment.md`, Tools): their tools cost tokens on every turn and in every subagent.
- **Choose each agent's model from its task, not its role**: the cheapest model that can do this task right, judged by what a miss would cost. Decide it, and its effort, when you write the brief, and name the condition that decided it in the agent log.

  | Model | When any of these holds |
  |---|---|
  | **Opus** | It writes, fixes or reviews code a SPEC non-negotiable rule guards (approval and press gates, run state, credentials, writes to the owner's systems or accounts). The design isn't settled in its brief: new contracts or architecture, a cross-module change, a platform API nobody has tried here. It redoes work that already failed on a cheaper model (a review blocker in its code, a fix round that left gaps, a builder that couldn't finish). It is the orchestrator. |
  | **Sonnet** (`model: "sonnet"`) | None of the above, and it needs judgment: UI, wiring, routes, tests, docs, a large change whose design the brief settles and whose tests prove it, reviews of anything not safety-critical, mechanical fixes. |
  | **Haiku** (`model: "haiku"`) | It needs no judgment: opening PRs, merging, CI checks, reading logs, a rename the tests prove. |

  - **Effort** follows Priority's Effort row. Pass the level on every launch, `medium` included: a launch without one takes the session's level or the model's default (`environment.md`).
  - **Split to keep Opus small.** A piece with an Opus-worthy core and a large settled bulk is split, so only the core runs on Opus.
  - **Cap what runs at once.** At most about four agents on a quality-first or middle-ground build, two on tokens first, and none launched once the plan's usage window (`environment.md`) is past about 70%: a plan limit stops every running agent mid-step, and their suites time each other out on one machine.
  - **Escalate on evidence, never mid-run.** Start each piece at the lowest model these rules allow; a failure moves its next round up one model. Never switch a running agent: it throws away its work.
- **Read what you vouch for; delegate what you only need a fact from.** Read yourself the SPEC text you rewrite, the options you show the owner, safety-critical diffs and the review findings you accept or reject. A fact you only need (where something is defined, what a page's markup holds, whether a route exists) comes from a read-only subagent (`Explore`), and builders get file paths, never your reading of the files.
- **Size each builder before launching it.** Its brief names the exact files to read and to change. When it reaches into more than about two subsystems, or its reading alone would take a large share of its ~250k-token budget, split it at a contract both halves can test on their own (each against a fake of the other side), committing the contract first as their shared base. When correctness depends on one mind holding the whole piece (a state machine and its gate), don't split it: give it one Opus builder with a staged brief (the contract first, then the implementation in commits) and a progress report once its context passes the compaction line (`pausing.md`), before a compaction could drop its state.
- **Keep the orchestrator's session for the build.** Answer side questions (status, the roadmap, costs) in a separate short session from the resume note: every orchestrator turn re-reads its whole history, so a question there costs as much as a build step and pushes it toward its next compaction.
- **Finish builders within the prompt cache's life where the work allows** (`environment.md`). A report that lands after the session's prompt cache has expired is read back at full price; size a brief toward a report inside about an hour, but never split a piece that needs one mind (above) for it.
- **Log the spend.** Each agent's model, effort, the condition that chose them, and its tokens (from its completion notice, `environment.md`) go in the resume note's agent log when it finishes, with what it produced, its review findings counted by the pass that found each first, and the fix rounds that followed.

## Review and merge

Every PR, an agent's into a phase branch or a day-to-day one into main:

- **Combined review, blind pass first.** One fresh subagent, on Opus for safety-critical pieces (anything a SPEC non-negotiable rule guards, plus credentials and writes to the owner's systems or accounts), on Sonnet otherwise. A comment, commit message or report that says what the code does anchors a reviewer on the claim, so it reviews in two passes (in tokens first, a PR with no safety-critical code skips pass 1: one Sonnet reviewer runs pass 2 on the real diff):
  1. **Blind.** Run `node ~/.claude/skills/orchestrated-build/templates/strip-comments.mjs <base> <dir>` in the branch's worktree and give the reviewer that comment-stripped copy of every changed file, SPEC's rules and the contracts, and nothing else: no builder report, brief, commit messages, PR body or your own conclusions. It reads the connected code it needs from the stripped copy or the repo's unchanged files, and writes its correctness and safety findings (by file and symbol, since the copy's line numbers differ) before it opens the real diff.
  2. **Commented.** Comment Sicko (`templates/comment-sicko.md`, the diff, and the project's extra keeps below) and `ponytail-review` on the real diff, checking every comment's claim against what pass 1 found, then pass 1's findings mapped to real file:line.
- **Mutation check** on safety-critical pieces, by the same reviewer after pass 2: for each guard a SPEC non-negotiable rule depends on, break it in the branch's worktree (invert the condition, return early, drop the call), run that guard's tests, and restore the file with `git checkout -- <file>`; it ends with a clean `git status` and commits nothing. A break counts as caught only by an assertion failure, never by a timeout. A break no test catches is a finding: the missing test is written before merge. The report lists each guard (file:line), the break, and the test that caught it.
- **Tag each finding** with the pass that found it first: blind, commented or mutation. Findings from your own end-to-end runs and real-thing checks are tagged end-to-end and real thing. The agent log counts them by tag.
- **Check every finding before it is fixed** (`receiving-review.md`): read it when you triage a review, and name it in every fix agent's brief.
- **Judge each Comment Sicko finding yourself.** A comment that admits a workaround gets its root cause fixed, or its constraint encoded as a type, test or lint. Keep SPEC section references (`SPEC §5.5`), safety-rule anchors and ponytail's `shortcut:` comments.
- **Fixes** on an agent's PR go back to its builder by SendMessage when Priority's Builders row allows; otherwise brief a fresh fix agent on top of `common.md`, its model chosen by the rules in Token budget: Opus when any finding it fixes is safety-critical or a fix round on the same piece already left gaps, Sonnet when every finding is mechanical (comment deletions, lint, renames, moves). A round with both splits only if the files are disjoint; otherwise it runs on Opus. A fix round on safety-critical code whose findings span more than one module is split at a contract before it starts (as builders are, Token budget), so each half reaches verify and the end-to-end suite inside its context; a round that stops before verify isn't done. On your own change, fix them yourself. Read safety-critical diffs yourself either way.
- **The PR body's `## Review` section** fills one line each: `- deslop:` (from the builder's report or your own pass), `- no-comments:` and `- ponytail-review:` (from the combined review; the ponytail-review line names the blind pass's findings and the mutation check's result).
- **Merge** only with `node scripts/merge-gate.mjs <pr> <owner/repo>` once CI is green, never `gh pr merge` directly.

## Day-to-day work

After the first phase, most work is a stream of single-theme changes. Each gets the lightest track that fits and ends in its own PR into main. Spec first still holds: when behaviour changes, SPEC.md changes in the same PR.

### Change track: one theme

1. Restate the change in a line or two. Ask only the questions whose answers change what you build, each with your recommended answer, all in one round; when there are none, say so and start. Before writing SPEC, show Owen the behaviour in a short summary and get his yes, so his refinements land once in the summary rather than as rewrites of SPEC.
2. Work in a worktree on its own branch, starting with `scripts/agent-setup.sh origin/main`, never in the main checkout.
3. Update SPEC.md first when behaviour changes.
4. Settle visual changes before code: show two or three options side by side (an Artifact, a scratch route or screenshots), let Owen pick, then build the pick, linking the option he picked in every brief that builds it and checking the result against it rather than against a description of it. The PR body carries before and after screenshots; in a private repo, push them to an orphan `pr-shots/<branch>` branch (`git hash-object -w`, `mktree`, `commit-tree`, so no checkout moves) and embed them by that commit's SHA.
5. Test the risky logic, then exercise the real thing.
6. Once `scripts/verify.sh` prints READY, follow `templates/deslop.md` on your diff against main, then run the combined review. Fix what holds up and fill the PR's `## Review` lines.
7. Open the PR and offer Auto-fix (`environment.md`, Tools); merge through the gate once CI is green.

### Bug track

1. Reproduce it first, with a failing test that shows the bug (`diagnosing-bugs`, then `tdd`). If you can't reproduce it, report what you tried instead of guessing at a fix.
2. Grep every caller, then fix the root cause once, in the shared code.
3. Keep the test as the regression test once you have watched it fail with the fix reverted and pass with it restored, then finish with steps 6 and 7 of the change track.

### Queue: several independent changes

- When Owen lists several changes that touch different files, start one session per change, each in its own worktree. Its brief names its files, its track and what done looks like. Changes that touch the same files go one after another in a single session.
- This session keeps the queue in the resume note: each change's session, branch, PR and state.
- **The coordinator hands over too**, after every 3 merges or at the cap on compactions, whichever comes first, from that note: it belongs to no stage, so nothing else makes it hand over, and it is the session most likely to run long.
- Merge in the order the PRs go green. When a later branch conflicts, merge main into it.

### Close each PR with a retro line

After each merge, ask: did anything in this change cost time that a script, hook, lint, test, AGENTS.md line or memory would have saved? If so, make it, as its own PR, or with Owen's OK when it lives outside the repo. (This is `phases.md` Phase 2's "same instruction twice" rule, applied at every merge.)

At the end of each part, also read the agent log (Token budget) and change the model, split and hand-over conditions only on its evidence, asymmetrically, so savings never cost quality:
- **Up on one failure.** A blocker in an agent's code, a fix round that left gaps, or a builder that couldn't finish moves that kind of task up a model or to a finer split. A compaction that lost something (the note's Compactions table) lowers the cap by one, to no lower than 0 (`pausing.md`).
- **Down only on a record.** A cheaper model, a coarser split or a later hand-over only after two or more parts at that level reviewed clean: no blockers and at most one fix round, and for a later hand-over, nothing lost after any compaction.

Name the log entries behind each change. The log's findings by pass show which pass found each finding first; which passes run is Owen's call, since on safety-critical work they are quality gates. Changes to this skill go to `owenbonc/orchestrator-skill` as a PR, tested first as `testing-changes.md` says, and the decision behind each goes in that repo's `DECISIONS.md`, not in the rule.

## Pausing and picking up

Long builds outlive one session's usage or context, so treat a hand-over or a compaction as routine. Read `pausing.md` before you hand over, pause or pick up from a note, and when a session nears or comes back from a compaction.

- **Keep a resume note current** (`templates/handover.md`) in the shared notes folder, updated at each milestone: an agent launched or reported, a PR merged, an owner decision. An abrupt stop then loses minutes, not the plan. Everything a successor needs (briefs, review reports, mutation sets and their results, logs) lives in that folder too, never in `/tmp` or the scratchpad, which a restart wipes. When you create the note, write its absolute path into `.claude/resume-note`, so the compaction hooks find it.
- **Hand over** at the end of a stage (Phases 0–6 run as Decide, Build and Ship sessions) and once a session reaches the cap on compactions (2 by default). Within a stage, and on the change, bug and queue tracks, let the session compact instead, and past the compaction line (about 340k tokens at the default) bring the note up to date, its Step in progress included, before it does. Check context at each note update (`pausing.md`, Measure it).

## Sleep mode

When the owner says they're going to sleep or will be away for hours and the work should carry on, read `sleep-mode.md` and run the queue alone until they're back.

## Standing rules

- Never code for backwards compatibility. Comments state the current truth only.
- Commit as `Owen Yan <100368790+owenbonc@users.noreply.github.com>` (repo-local `git config`), with no Claude co-author trailers and no "Generated with Claude Code" footers: Owen is the sole credited author. Push with `git -c credential.helper='!gh auth git-credential' push` when plain https auth fails.
- Never commit secrets, `.env`, local data, or personal content (CVs, emails, Notion pages). Fixtures are synthetic or trimmed public data.
- Outward actions (pushing, posting, sending, writing to the owner's Notion or email) need the owner's go-ahead the first time in a project. Say what you'll do before doing it.
- A skill with its own repo has GitHub as its main copy, and Notion's is a read-only mirror: nobody edits it directly. Each merge updates every copy together, one way: the installed one, Notion (`notion-upload-skill`, then download it and compare) and the claude.ai upload when it has one (`environment.md`, Tools). A skill with no repo keeps Notion as main.
- The owner's Notion: use the attached Notion connector (its `notion-*` tools); a second Notion MCP, such as makenotion's plugin, is the same hosted server again. Fetch a database's schema (`notion-fetch`) before writing a row, and use its exact property names and options. An app that reads Notion finds its databases by data source id and its properties by name, so never duplicate a database, rename a property or option, or move a database away from the page its integration is connected to without changing the app with it. Prefer trash (restorable for 30 days) to deletion, and back up before a bulk change.
- Clean up worktrees after each PR merge, at each hand-over, and when disk is under about 10 GB: from any checkout, `node ~/.claude/skills/orchestrated-build/templates/clean-worktrees.mjs` reports what would go and why the rest stay. Adding `--apply --notes <durable folder>` (plus `--port <n>` for a live app) removes only worktrees already on `origin/main` where no process has its cwd. Every untracked file moves to that folder first, an ignored file that isn't regenerable by name keeps the worktree, and the ignored files that go are printed. The folder has to outlive the session, so never a session's notes folder. An exit of 1 means stop and look.
- Keep the owner posted in short status lines while agents run (`sleep-mode.md` while they're away), and never predict an agent's result before its report arrives.
