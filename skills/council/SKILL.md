---
name: council
description: Council of independent models from different providers. Use when the user asks for a council review of a code change, or a council investigation of an issue or task before implementation.
---

# Council

Put one question to a council of blind, independent models. Verify their claims yourself and report what the evidence supports. Pick the branch and read its file now:

- **Review** a change (PR, branch, commit, patch, or local changes): [references/review.md](references/review.md).
- **Investigate** an issue or task before implementation: [references/investigate.md](references/investigate.md).

The output is a report. Edit code, push, or post comments only when the user or a calling workflow authorizes it.

## 1. Pin the target

Follow the branch file's **Target** section. Record the snapshot every member will see: base and head SHAs, the local diff, or the system version and observation time.

Done when the branch file's Target criterion holds.

## 2. Convene the council

Launch three independent members in parallel: the latest **Astra** (OpenAI), the latest **Opus** and the latest **Fable** (both Anthropic). Run each on high reasoning effort, and in Fast mode where the model offers it.

Give every member the full brief from the branch file.

- Resolve "latest" from the host's live model list, never from memory: the highest version in each family. Read the option names for effort and speed from the same list.
- If a model has no Fast mode, run it at standard speed and say so in the report.
- If a whole family is unavailable, name the gap and get the user's approval before substituting a model. Keep investigating while you wait. A replacement takes the original seat.
- Without cross-provider delegation, report the council as blocked. Two runs of one model, or you alone, make no council.
- Give every member the same packet: the snapshot, raw requirements, repository instructions, source locations, and raw evidence or check results. Leave your own hypothesis out.
- Launch members blind, before any member sees another's conclusions. Each is a read-only leaf.

### Terminal hosts

In Claude Code or Codex CLI, use a native subagent only if it can select the exact model and high effort. Otherwise run the headless command from the repository, with separate brief and output paths for each member.

| Member | Command |
| --- | --- |
| Astra | `codex exec --ephemeral -s read-only -m <astra-id> -c model_reasoning_effort='"high"' -c service_tier='"priority"' -C <repo> -o <out> - < <brief>` |
| Opus | `claude -p --model opus --effort high --settings '{"fastMode":true}' --permission-mode plan --output-format json < <brief> > <out>` |
| Fable | `claude -p --model fable --effort high --settings '{"fastMode":true}' --permission-mode plan --output-format json < <brief> > <out>` |

- For Codex, take `<astra-id>` from `codex debug models`: the highest-versioned `astra` slug. Add `--skip-git-repo-check` outside a Git repository.
- For Claude, `opus` and `fable` are aliases for the latest model. In the JSON output, read the report from `result`, the actual model from `modelUsage`, and the actual speed from `usage.speed`.
- Inside Rex, you may instead open each member in its own pane (`rex` skill) so the user can watch, but still collect reports from the output files.

Give each member the full **Brief** section from the branch file, the absolute path to [reuse before implementation](references/reuse-before-build.md), and the following instructions.

> Read the reuse gate. Trace the existing data/code path and supply its decision record for each proposed addition; a list of reusable symbols is insufficient. Challenge unnecessary changes and conflicts between the story and existing behavior. Cite a source location for every claim. Separate verified facts from hypotheses. Report your verification limits. Make no edits, post no comments, and launch no agents.

Done when every member has returned a report.

## 3. Reconcile

- Group claims by root cause or decision. Verify every decisive claim against source yourself, with a focused reproduction or experiment where practical. Apply the branch file's **Reconcile** notes.
- Judge by evidence, not votes. Keep a substantiated claim even when one member alone made it. Dismiss a false one with a concrete reason.
- Settle disagreements with source, a test, or a focused re-check by the same members.
- **Deadlock**: two consecutive re-checks bring no new evidence. Stop, report the disagreement, its evidence, and the missing evidence, access, or decision, and mark the council incomplete.
- Recheck the snapshot before reporting. If it moved, cover the delta, or scope the report to the original snapshot.

Done when every claim is verified, dismissed with a reason, or open with its missing evidence named.

## 4. Report

Follow the branch file's **Report** section. Always state the actual model versions, effort and speed used, the verification you performed, the limits, and the status: complete, partial, blocked, or inconclusive. Council agreement is evidence, not proof.
