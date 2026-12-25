# Review branch

## Target

Accept a PR, branch, commit, commit range, patch, or local changes. With no target, review staged, unstaged, and relevant untracked changes. Resolve the intended base and record the base and head SHAs, or the diff and file state for local edits.

Read the task or issue and the PR description. Trace the connected code: callers, interfaces, tests, configuration, and dependencies.

Read [reuse before implementation](reuse-before-build.md) and apply its review section. Audit new queries, fields, data fetches, and abstractions against existing paths outside the diff. Obtain the reuse decision record when available; independently reconstruct it when missing. A missing record alone is not a code defect, but an addition without a demonstrated gap remains an unresolved design finding.

Done when the base resolves, the diff is non-empty, and you can state the intended behavior in one sentence. Ask for a target when none of these hold. Report missing context as missing context, not as a defect.

## Brief

> **Verify that the solution is sound, and find ways to simplify it.** Both halves matter equally: a correct change that is bigger than it needs to be, or that solves a problem differently from the rest of the codebase, is not finished.
>
> Return one report with two sections, **Soundness** and **Simplification**. If the solution is sound, say so. If the diff has no additions, report zero additions audited.
>
> Focus on real use. Before pursuing a possible failure, identify who or what would trigger it and why that is likely in practice. Ground it in a normal workflow, a routine failure such as a timeout, or evidence that it actually happens. Skip contrived inputs, unlikely chains of events, and safeguards for hypothetical future uses. A synthetic reproduction alone cannot establish likelihood.

### Soundness

> Does this solve the right problem, and does it work? Judge the approach first, then the code, against the requirements and repository instructions. Check correctness, missed callers, regressions, error handling, and test quality, plus security, accessibility, and performance where the change touches them. Prioritize defects the change introduces or exposes. For each finding, give the location, triggering condition, user impact, evidence, and smallest correction.

### Simplification

> What could be deleted, reused, or done the way this codebase already does it? The best simplification is code that need not exist; the next best is code that looks like its neighbors. Treat a departure from an existing pattern as a finding unless a requirement forces it.
>
> 1. **List every addition in the diff**: new files, exported functions and helpers, dependencies, events or topics, API operations and fields, config variables, stored state, test helpers and fakes, and every block that parses, formats, validates, retries, maps errors, or talks to an external service by hand.
> 2. **For each addition, run three searches and keep what you ran:**
>    - **Sibling:** where does this repository already do the same job? Open the two nearest features that do it and compare how. The pattern counts even when no document states it.
>    - **Library:** does an installed dependency, a shared package, or a framework option already do this?
>    - **Rule:** what do the repository's agent files, skills, and docs for this area say?
> 3. **Return one row per addition**, most important first:
>
>    | Addition (file:line) | Closest precedent (file:line), or the searches that found none | Same or different | Smaller or more conventional alternative, with rough size | Confidence |
>    | --- | --- | --- | --- | --- |
>
> Then look at the change as a whole: is there a smaller design that meets the same requirements? Flag code that is longer or more indirect than the job needs: a wrapper around every call, flexibility nothing uses, the same value declared twice, one handler that does everything. Say plainly when an addition is fine. A row with no precedent must show its searches; "none found" alone is not a result.
>
> Two examples of what to catch. A new workflow exported the Slack-sending helper so it could post its own message, when every other feature publishes an event and one sender builds and posts it. A function stripped HTML with regexes and a hand-made entity table, when a parser library was already in the lockfile.

## Reconcile

- Confirm each finding applies to the snapshot. A pre-existing defect counts when the change makes it reachable or worse.
- Apply the same real-use test before ranking findings. Omit obscure scenarios from the entire report, including suggested tests, follow-up work, and residual risks.
- A simplification must keep the required behavior. Confirm that it does before reporting it.
- An addition marked "different" is a finding once you have opened the precedent and confirmed it does the same job. The precedent is the evidence: an unwritten pattern that the rest of the code follows counts as much as a documented one. Dismiss it only with the requirement the existing path cannot meet.
- Check each member's report for both sections and one Simplification row per addition. Ask that member to complete any missing work. If a report remains incomplete, mark the council partial and identify the gap.
- Formatting and naming taste count only when they break a documented convention or cause a material maintenance cost.

## Iterate

**Keep reviewing and iterating until every member agrees that the code is as good and as simple as it can be, for at most 5 rounds.** The first blind review is round 1.

- **Fixes authorized:** apply the verified findings with the smallest correction that fits repository patterns, rerun affected checks, and send the new snapshot to all three members for a fresh blind review. Repeat.
- **Report only:** leave the code alone. Send the reconciled findings back to the members and iterate until they agree on the list: nothing wrong in it, nothing missing from it.
- End each round by asking every member: "Is there anything left to fix or simplify that is worth changing? If not, say so plainly."
- A new objection needs the same evidence as a first-round finding. Dismissed claims stay dismissed unless new evidence appears, and taste does not keep the loop open.
- If members still disagree and rounds stop producing new evidence, apply the **Deadlock** rule in the main skill. Never report agreement that a member did not give.
- After round 5, stop. Mark the council partial and list what is still open, who objects, and any fixes that no round has reviewed.

Done when all three members agree on the same final snapshot (nothing left worth changing, or for report only, the findings list is complete and correct), the council is deadlocked, or round 5 ends.

## Report

Open with a one-line verdict: is the solution sound, and can it be simpler? Then list soundness findings in severity order: critical, high, medium, or low, by impact and likelihood. For each finding:

- **Severity and problem.**
- **Location:** a clickable file and line, or the smallest changed range.
- **Evidence and effect:** the triggering condition, the observed behavior, and why it matters.
- **Correction:** the smallest fix.

Next, always include a section **Ways to simplify**, largest saving first: the number of additions audited, then one line per confirmed simplification with the code, the simpler alternative, and the precedent when it departs from a repository pattern. When there are none, say so and give the number audited; an empty section without the count means the audit did not happen.

Then state the reviewed scope and snapshot, the number of rounds, and whether all members agreed. If there are no actionable findings, say so directly. Mention only concrete gaps in verification that matter for real use.
