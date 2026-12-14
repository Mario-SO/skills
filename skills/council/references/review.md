# Review branch

## Target

Accept a PR, branch, commit, commit range, patch, or local changes. With no target, review staged, unstaged, and relevant untracked changes. Resolve the intended base and record the base and head SHAs, or the diff and file state for local edits.

Read the task or issue and the PR description. Trace the connected code: callers, interfaces, tests, configuration, and dependencies.

Read [reuse before implementation](reuse-before-build.md) and apply its review section. Audit new queries, fields, data fetches, and abstractions against existing paths outside the diff. Obtain the reuse decision record when available; independently reconstruct it when missing. A missing record alone is not a code defect, but an addition without a demonstrated gap remains an unresolved design finding.

Done when the base resolves, the diff is non-empty, and you can state the intended behavior in one sentence. Ask for a target when none of these hold. Report missing context as missing context, not as a defect.

## Brief

> Complete both passes independently. Return one report with **Defects** and **Patterns** sections. If you find no defects, say so. If the diff has no additions, report zero additions audited.
>
> Focus on real use. Before pursuing a possible failure, identify who or what would trigger it and why that is likely in practice. Ground it in a normal workflow, a routine failure such as a timeout, or evidence that it actually happens. Skip contrived inputs, unlikely chains of events, and safeguards for hypothetical future uses. A synthetic reproduction alone cannot establish likelihood.

### Defects brief

> Review the change and its connected code against the requirements and repository instructions. Check correctness, missed callers, regressions, error handling, test quality, and unnecessary complexity, plus security, accessibility, and performance where the change touches them. Prioritize defects the change introduces or exposes. For each finding, give the location, triggering condition, user impact, evidence, and smallest correction.

### Patterns brief

> Compare the change with existing code. Identify work the repository or its dependencies already do and departures from repository patterns.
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
> Also flag code that is longer or more indirect than the job needs: a wrapper around every call, flexibility nothing uses, the same value declared twice, one handler that does everything. Say plainly when an addition is fine. A row with no precedent must show its searches; "none found" alone is not a result.
>
> Two examples of what to catch. A new workflow exported the Slack-sending helper so it could post its own message, when every other feature publishes an event and one sender builds and posts it. A function stripped HTML with regexes and a hand-made entity table, when a parser library was already in the lockfile.

## Reconcile

- Confirm each finding applies to the snapshot. A pre-existing defect counts when the change makes it reachable or worse.
- Apply the same real-use test before ranking findings. Omit obscure scenarios from the entire report, including suggested tests, follow-up work, and residual risks.
- A patterns row marked "different" is a finding once you have opened the precedent and confirmed it does the same job. The precedent is the evidence: an unwritten pattern that the rest of the code follows counts as much as a documented one. Dismiss a row only with the requirement the existing path cannot meet.
- Check each member's report for both sections and one patterns row per addition. Ask that member to complete any missing work. If a report remains incomplete, mark the council partial and identify the gap.
- Formatting and naming taste count only when they break a documented convention or cause a material maintenance cost.
- When fixes are authorized, apply the smallest correction that fits repository patterns, rerun affected checks, and send material fixes to a fresh blind review.

## Report

Lead with findings in severity order: critical, high, medium, or low, by impact and likelihood. For each finding:

- **Severity and problem.**
- **Location:** a clickable file and line, or the smallest changed range.
- **Evidence and effect:** the triggering condition, the observed behavior, and why it matters.
- **Correction:** the smallest fix.

After the defects, always include a section **Departures from repository patterns**: the number of additions audited, then one line per confirmed departure with the addition, the precedent, and the conventional alternative. When there are none, say so and give the number audited; an empty section without the count means the audit did not happen.

Then state the reviewed scope and snapshot. If there are no actionable findings, say so directly. Mention only concrete gaps in verification that matter for real use.
