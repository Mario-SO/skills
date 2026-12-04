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

Launch four independent members, one per model:

| Model | Preferred speed | Review lens |
| --- | --- | --- |
| GPT-6.2 Sol | Ultrafast | Defects |
| Fable 5.2 | Fast, when supported | Patterns |
| Opus 5.5 | Fast, when supported | Defects |
| GPT-6.2 Astra | Fast, when supported | Patterns |

A review splits the seats by lens, one model of each provider per lens, because a member asked for both spends its attention on defects and skims the comparison with existing code. Each member gets only its own lens brief from the branch file. An investigation has one brief; every seat gets it.

- Look up exact model identifiers and supported speed options through the host. Pass the advertised speed settings explicitly when launching each member. If the preferred speed is unavailable, use the fastest supported speed for that same model and disclose it. Keep reasoning effort independent of speed; preserve the host default unless the user specifies it.
- If a requested model is unavailable, name the gap and get the user's approval for a specific alternative. Keep investigating while you wait. Keep the council to these four seats; an approved replacement fills its original seat.
- Without cross-provider delegation, report the council as blocked. Two runs of one model, or you alone, make no council.
- Give every member the same packet: the snapshot, raw requirements, repository instructions, source locations, and raw evidence or check results. Leave your own hypothesis out.
- Launch members blind, before any member sees another's conclusions. Each is a read-only leaf.

### Terminal hosts

A terminal agent (Claude Code, Codex CLI) has cross-provider delegation through the other lab's headless CLI, which runs each model in its own official harness. Use it before reporting the council as blocked.

| Seat | From Claude Code | From Codex CLI |
| --- | --- | --- |
| GPT-6.2 Sol | `codex exec --ephemeral -s read-only -m gpt-6.2-sol -c service_tier='"ultrafast"' -C <repo> -o <out> -` | native subagent, or the same command |
| GPT-6.2 Astra | `codex exec --ephemeral -s read-only -m gpt-6.2-astra -c service_tier='"priority"' -C <repo> -o <out> -` | native subagent, or the same command |
| Fable 5.2 | native subagent, model `fable` | `claude -p --model claude-fable-5-2 --permission-mode plan --output-format json < <brief>` |
| Opus 5.5 | native subagent, model `opus` | `claude -p --model claude-opus-5-5 --permission-mode plan --output-format json < <brief>` |

- Write the brief to a file and pipe it on stdin (`-` for `codex exec`). Add `--skip-git-repo-check` outside a git repo. Read each member's report from `-o <out>` or the JSON `result`.
- Launch all four in parallel (background shell jobs, or parallel subagent calls) so no member waits on another.
- Codex speed ids come from `~/.codex/models_cache.json` (`service_tiers`: `priority` = Fast, `ultrafast` = Ultrafast). For `claude -p`, read `usage.speed` from the JSON output; if it is `standard`, report the Claude seat as run at standard speed.
- Inside Rex, you may instead open each member in its own pane (`rex` skill) so the user can watch, but still collect reports from the output files.

Brief each member with the branch file's **Brief** (for a review, the brief of its lens), the absolute path to [reuse before implementation](references/reuse-before-build.md), and:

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
