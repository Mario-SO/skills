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

Launch one independent member per row in parallel. Request Fast mode for all three.

| Model | Model ID | T3 Code `target.options` |
| --- | --- | --- |
| GPT-6.3 Astra | `gpt-6.3-astra` | `{"serviceTier":"priority"}` |
| Opus 5.5 | `claude-opus-5-5` | `{"fastMode":true}` |
| Fable 5.2 | `claude-fable-5-2` | `{"fastMode":true}` |

For a review, give every member both the **Defects** and **Patterns** briefs. For an investigation, give all three the same investigation brief.

- Check the host's model IDs and speed options. Set Fast explicitly for each member. Preserve the default reasoning effort unless the user specifies it.
- If a model or Fast mode is unavailable, name the gap and get the user's approval before substituting a model or speed. Keep investigating while you wait. A replacement takes the original seat.
- Without cross-provider delegation, report the council as blocked. Two runs of one model, or you alone, make no council.
- Give every member the same packet: the snapshot, raw requirements, repository instructions, source locations, and raw evidence or check results. Leave your own hypothesis out.
- Launch members blind, before any member sees another's conclusions. Each is a read-only leaf.

### Terminal hosts

In Claude Code or Codex CLI, use a native subagent only if it can select the exact model and Fast mode. Otherwise run the corresponding headless command from the repository. Replace the placeholders with separate brief and output paths for each member.

| Member | Command |
| --- | --- |
| GPT-6.3 Astra | `codex exec --ephemeral -s read-only -m gpt-6.3-astra -c service_tier='"priority"' -C <repo> -o <out> - < <brief>` |
| Opus 5.5 | `claude -p --model claude-opus-5-5 --settings '{"fastMode":true}' --permission-mode plan --output-format json < <brief>` |
| Fable 5.2 | `claude -p --model claude-fable-5-2 --settings '{"fastMode":true}' --permission-mode plan --output-format json < <brief>` |

- For Codex, add `--skip-git-repo-check` outside a Git repository. Read the report from `<out>`.
- For Claude, read the JSON `result` and check `usage.speed`. Report any automatic fallback to standard speed or missing speed confirmation.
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

Follow the branch file's **Report** section. Always state the actual models and speed settings used, any unsupported speed requests, the verification you performed, the limits, and the status: complete, partial, blocked, or inconclusive. Council agreement is evidence, not proof.
