# Testing a change to this skill

Read before you open a PR that changes how this skill makes an agent behave: a rule, a threshold, a brief or report template, a hook's output. A rename, a broken link or a typo needs none of this.

Test a rule the way you test code: watch it fail first. If no agent gets the behaviour wrong without your change, the change fixes nothing and stays out.

## 1. Name the failure and pick the form

Start from a real failure: the agent log, the note's record of where the rules didn't hold, the Compactions table, or Owen's report. Then write the form that fits it.

| The agent … | Write | Not |
|---|---|---|
| knows the rule and breaks it under pressure | a plain rule, each excuse it gave with the answer to it, and the signs it is about to break it | soft wording ("prefer", "consider") |
| follows the rules, but its output has the wrong shape (a bloated brief, a buried verdict) | a recipe: the parts the output has, in order | a list of don'ts, which agents negotiate with |
| leaves out something from output it already produces | a required slot in the template it fills in | a reminder near the template |
| should act differently depending on something | a condition on something it can observe ("when the brief names a report file") | a rule plus an exception clause |

Never add "unless it matters": a nuance clause reopens the rule. Write a real exception as its own condition. An exemption ("this doesn't apply to X") doesn't stop the rule reaching X; restructure so it can't.

## 2. Micro-test the wording

Before any full run:

1. One fresh subagent per sample, on the model that will really read the rule (Opus for the orchestrator's, Sonnet for a builder's), given the context the rule lives in (the whole `SKILL.md` or brief, not the rule alone) and a task that tempts the failure.
2. Always run a control without the change. If the control doesn't fail, there is nothing to fix: stop.
3. At least five samples per variant; one sample lies.
4. Read every flagged answer yourself: a quoted counter-example looks like a hit to a script.
5. Watch the spread. Wording that binds makes the samples converge; five readings in five samples means change the form, not add words.

## 3. Pressure-test what agents have reason to skip

A gate, a threshold or anything that costs time also gets scenarios with three or more pressures at once (Owen waiting, a deadline, hours already spent, a reviewer saying it's fine), real paths, concrete options and a forced choice. Record the excuses word for word; each becomes an answer in the rule or a sign to watch for. Rerun until the agent chooses right and cites the rule. When it chooses wrong with the rule in front of it, ask it how the rule should have been written, and judge whether the fault is the wording, where the rule sits, or neither.

## 4. Record it

The PR body lists the scenarios, the control's and the change's results (samples and failures), and the excuses the change answers. The `DECISIONS.md` line names the failure that prompted it.

Adapted from Superpowers' writing-skills (obra/superpowers, MIT).
