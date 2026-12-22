# orchestrator-skill

My default workflow for agentic coding projects, as a Claude Code skill. The `orchestrated-build` skill makes Claude the orchestrator: it owns the spec, the contracts, the merges and the final verification, while subagents write most of the code and I make the decisions.

## How it works

The skill sizes each request first, then picks a track:

```mermaid
flowchart TD
    R[Request] --> PQ{Priority}
    PQ -->|quality first, the default| QF[Stronger model when unsure, about four agents at once, fresh fix agents, full UI polish]
    PQ -->|middle ground| MG[As quality first, but a builder takes its own fixes and a queue gets one combined review]
    PQ -->|tokens first| TF[Cheaper model when unsure, about two agents at once, a builder takes its own fixes, UI audit only]
    QF --> S{Size it}
    MG --> S
    TF --> S
    S -->|quick edit or question| D[Just do it]
    S -->|one theme| C[Change track]
    S -->|bug| B[Bug track]
    S -->|several changes| Q[Queue: one session per change]
    S -->|new project or phase| P[Phases 0-6]
    Q --> C
    Q --> B
    P --> G[Grill until SPEC.md is agreed]
    G --> F[Foundation: repo, CI, contracts]
    F --> A[Parallel agents in worktrees]
    A --> V
    C --> V
    B --> V
    V[verify.sh prints READY, then deslop] --> NS{Tokens first with nothing safety-critical?}
    NS -->|no| BL[Blind review of comment-stripped code]
    NS -->|yes, one Sonnet pass| RV
    BL --> RV[Comment Sicko and ponytail-review on the real diff]
    RV --> MU[Mutation check of the safety guards]
    MU --> PR[PR with filled Review section]
    PR --> M[merge-gate once CI is green]
```

| Request | Track |
|---|---|
| Quick edit or question | Just do it |
| One theme: a feature, a UI pass, a refactor | Change track |
| A bug | Bug track: failing test first, then root-cause fix |
| Several independent changes | Queue: one session per change |
| New project, new phase, or modules sharing new contracts | Phases 0–6 |

The phases (`phases.md`):

0. Gather facts before asking anything
1. Grill until `SPEC.md` is agreed
2. Set up the repo: branch, CI, `verify.sh`, merge gate, main-checkout guard
3. Build a foundation, then fan out parallel agents in worktrees
4. One PR per agent, then verify the real thing
5. Independent review of the whole phase against the spec
6. Ship

Every PR gets a combined review: a blind first pass on a comment-stripped copy of the changed code (`templates/strip-comments.mjs`), so no comment, commit message or builder report anchors the reviewer; then Comment Sicko and `ponytail-review` on the real diff; then a mutation check that breaks each safety guard in turn, where a break no test catches gets its test before merge. The PR fills its `## Review` section and merges only through `scripts/merge-gate.mjs` once CI is green. Long builds compact within a stage, with hooks that tell the summary what to keep and put the resume note back, and continue in a fresh session per stage.

Ask it to carry on while you sleep and it runs in sleep mode: it works what doesn't need you, merges nothing, stops every PR at green, waits out the usage limit on a timer, and logs the night in `MORNING.md`, with a plain summary on top.

Each agent's model follows its task, not its role: Opus for code a non-negotiable rule guards or a design not yet settled, Sonnet for settled work that needs judgment, Haiku for work that needs none. Every choice is logged with its tokens, moves up a model on one failure and down only on a record of clean parts. Each request runs **quality first** (the default), **middle ground** or **tokens first**, named in the request or by a `Priority:` line in the project's AGENTS.md. Middle ground is quality first with two savings: a fix round goes back to the agent that built the branch while it is under about 240k tokens of context, and a queue gets one combined review of its branches merged together instead of a re-review after each fix round. Tokens first picks cheaper models and effort, sequences builders, trims UI polish and the end-to-end runs, and drops the blind review for code that isn't safety-critical. None of this bends the quality gates: an agreed SPEC, `verify.sh` READY, the real thing exercised, the blind review and mutation check on safety-critical code, and merges through the gate.

## Layout

```
DECISIONS.md     the decisions behind the rules, dated (not installed)
orchestrated-build/
  SKILL.md       sizing, tracks, priority, token budget, review and merge rules
  phases.md      Phases 0–6 and adopting an existing repo
  pausing.md     hand-overs, compaction, pausing and picking up
  sleep-mode.md  working while I'm away
  receiving-review.md  checking review findings before fixing them
  testing-changes.md   testing a change to this skill before its PR
  environment.md what the rules rely on from the app, Claude Code and the machine
  templates/     files copied into a project: AGENTS.md, ci.yml, verify.sh,
                 merge-gate.mjs, guard-main-checkout.mjs (each with its test),
                 agent-setup.sh, agent and review briefs, hand-over note, module map;
                 strip-comments.mjs, which makes the blind review's copy; and
                 clean-worktrees.mjs (with its test), which removes merged worktrees;
                 compact-hooks.mjs (with its test), which steer compaction
```

## Install

Copy the skill into your user skills folder:

```bash
cp -R orchestrated-build ~/.claude/skills/
```

Then ask Claude to build something ("new project", "spec this", "delegate to agents"), or invoke it directly with `/orchestrated-build`.

## Dependencies

The skill calls other skills by name and expects them to be installed: `grilling`, `diagnosing-bugs`, `tdd` (mattpocock/skills); `ponytail` and `ponytail-review`; pstack's `poteto-mode` principles; `impeccable` and Emil Kowalski's UI skills for UI work; `thermo-nuclear-code-quality-review`; `claude-api`. Comment Sicko and deslop are bundled in `templates/`.

It is written for my setup (identity, GitHub account, Notion rules in the standing rules of `SKILL.md`), so edit those before reusing it.
