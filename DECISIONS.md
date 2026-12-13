# Decisions

The decisions behind the skill's rules, newest first. The rules state only the current truth; this file keeps when and why. It sits outside `orchestrated-build/`, so it isn't installed or loaded with the skill. Add a line with every PR that changes a rule.

| Date | Decision | Where the rule lives |
|---|---|---|
| 13 Dec 2026 | Borrowed from Superpowers (obra/superpowers, MIT), in files read only when needed: how to check review findings before fixing them, and how to test a change to this skill against a control before its PR. Verification claims name the command run fresh; a regression test is seen to fail with the fix reverted. Not installing Superpowers itself, since it is a competing workflow that triggers at every session start. | `receiving-review.md`, `testing-changes.md`, `templates/common-brief.md` |
| 13 Dec 2026 (trial) | Claude Code now compacts at about 400k tokens. Within a stage and on the day-to-day tracks, a session compacts instead of handing over at 280k: hooks tell the summary what to keep and put the note's live sections back, a session hands over after its second compaction, and sleep mode compacts instead of stopping at the ceiling. Stage boundaries still hand over, and a one-mind builder writes its progress report past about 340k. Compaction keeps builders' reports reaching their session and skips the cold start; the cap moves on the note's Compactions table. | `pausing.md`, `templates/compact-hooks.mjs` |
| 13 Dec 2026 | Every context threshold is a token count, whatever the model's window: hand over past about 280k, ceiling about 340k, a builder takes its own fix round under about 200k (240k in middle ground). This settles a clash between the Fixes rule, which reasoned in percentages, and the 7 December change, which reasoned in tokens. | `SKILL.md` Priority, `pausing.md` |
| 13 Dec 2026 | Priority's Builders row is the one rule for who takes a fix round. In tokens first, a builder takes any finding that isn't safety-critical, not only local, mechanical ones. | `SKILL.md` Priority |
| 13 Dec 2026 | Keep all three priorities, middle ground included. | `SKILL.md` Priority |
| 13 Dec 2026 | When instructions disagree: Owen's word, then SPEC, then AGENTS.md, then this skill and its briefs, then other installed skills. | `SKILL.md` Skills, `templates/AGENTS.md` |
| 13 Dec 2026 | What the rules rely on from the app, Claude Code and the machine lives in one file. Review findings are tagged by the pass that found them first, and the agent log counts them, so which passes earn their cost can be judged on evidence. | `environment.md`, `SKILL.md` Review and merge |
| 13 Dec 2026 | Hand-over details and sleep mode move out of `SKILL.md` into files read when they apply, so day-to-day sessions load less. | `pausing.md`, `sleep-mode.md` |
| 7 Dec 2026 | Hand over past 70% context and at once at 85%, sized for a 400k-token window (about 280k and 340k tokens), since what wears a session down is the token count. | `pausing.md` |
| 27 Oct 2026 | Middle ground: a fix round goes back to the agent that built or last fixed the branch while it has room, unless a safety-critical finding needs a stronger model than it runs on. | `SKILL.md` Priority |
| 27 Oct 2026 | Middle ground: after a fix round, a queue gets one combined review of all its branches merged together, which also catches clashes in shared files. | `SKILL.md` Priority |
| 26 Oct 2026 | Tokens first: a PR with no safety-critical code gets one Sonnet pass on the real diff (Comment Sicko and `ponytail-review`), no blind pass. | `SKILL.md` Priority |
