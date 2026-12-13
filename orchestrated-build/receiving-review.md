# Receiving review findings

Read when you triage a review's findings (`SKILL.md` Review and merge, `phases.md` Phase 5); every fix agent's brief names it too. A finding is a claim to check, not an instruction: the reviewer saw less context than you have, and a fix built on a wrong finding is a new bug.

## Before fixing anything

For each finding:

1. Restate it in your own words as the failure it predicts. If you can't, it is unclear.
2. Check it against the code: does the failure actually happen here? Reproduce it with a test where you can.
3. Find why the code is the way it is: SPEC, a decision in the note, a comment's reason, `git log` on the lines.
4. When it asks for more ("handle this properly", "add metrics"), grep for real callers first. Nothing calls it: remove it rather than build it out.
5. Give it a verdict: holds (fix it), wrong for this code (reject it with the evidence), or can't be checked without something you lack (say what, and ask).

When any finding is unclear, settle it before fixing any of them: findings are often related, and fixing half on a guess builds the wrong thing. A finding that conflicts with SPEC or one of Owen's decisions goes to Owen, never into the code.

## Fixing

- Blockers and safety-critical findings first, then simple fixes, then complex ones.
- One finding at a time, with its tests run after each and `scripts/verify.sh` at the end.
- A finding about behaviour gets a failing test before its fix, as in the bug track.

## Reporting back

The report lists every finding with its verdict:

- Fixed: what changed and where, in a line.
- Rejected: the evidence (the test, the line, the SPEC paragraph), not an opinion.
- Blocked: the question and who can answer it.

If you rejected a finding and later found the reviewer right, say so in a line and fix it. No thanks or praise for the review: the fix is the acknowledgement.

Adapted from Superpowers' receiving-code-review (obra/superpowers, MIT).
