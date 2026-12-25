# Mario's skills

Agent skills for work I want to delegate from start to finish.

## Install

Install with the [Skills CLI](https://github.com/vercel-labs/skills). Add `-g` to install across projects; the installer lets you choose your agent.

```sh
npx skills@latest add Mario-SO/skills --skill all-in council polish-landing
```

`council` also installs on its own:

```sh
npx skills@latest add Mario-SO/skills --skill council
```

## all-in

**What it does.** Takes a task, issue link, or Markdown file to a reviewed, ready-for-review PR. It runs a council investigation, implements the lean fix, runs a council review, opens the PR, and resolves Bugbot findings. Merging stays with you.

**When to reach for it.** You invoke it by name; the agent won't reach for it on its own.

```text
Use all-in to fix https://github.com/owner/repo/issues/123
```

**Requirements.** The `council` skill, push and PR access, cross-provider agent delegation, and a Bugbot integration. UI tasks also need browser capture and image upload.

**Common questions.**

- *Who owns the PR?* `Mario-SO` by default. Name another owner when you invoke it. GitHub sets authorship from the authenticated account.
- *What goes in the PR?* At most 200 words of before, after, and verification, plus a before and after visual when behavior changes. UI changes get real screenshots.

**It's working if** the final report names both councils' models, Bugbot has completed on the PR's latest head, and every blocked gate is reported as blocked.

## council

**What it does.** The council runs the latest Astra, Opus, and Fable models on high effort, in Fast mode where available. In a review, each model independently verifies that the solution is sound and finds ways to simplify it, including departures from repository patterns. Rounds repeat until all three agree nothing is left worth changing, the council reports a deadlock, or five rounds have run. The council can also investigate an issue before implementation. The coordinator verifies the models' claims and reports what the evidence supports.

**When to reach for it.** Type it, or the agent reaches for it when you ask for a council review or investigation.

```text
Use council to review https://github.com/owner/repo/pull/123
Use council to investigate https://github.com/owner/repo/issues/123
```

**Common questions.**

- *Does it change code?* It reports by default. Ask explicitly for fixes or posted review comments.
- *What if a model is unavailable?* It asks you to approve a specific substitute. A model without Fast mode runs at standard speed. Without cross-provider delegation, it reports the council as blocked.

**It's working if** every finding has a location and evidence, a substantiated finding survives even when one member alone raised it, and partial councils say so.

## polish-landing

**What it does.** Runs your app in The Browser, ranks the five biggest hierarchy and density problems, then fixes them. It checks every page on cold 3G, follows the main flows with touch and mouse, and trims initial JavaScript and web fonts.

**When to reach for it.** Invoke it by name for a full polish pass. Name a page to limit the scope.

```text
Use polish-landing on the marketing site, including pricing and signup.
```

**Requirements.** A runnable production build, The Browser, screenshot and video capture, network throttling, performance tracing and font tooling.

**It's working if** every fix has paired screenshots and videos, each route has before and after measurements, and the font changes pass a pixel comparison.

## Writing approach

Written with Matt Pocock's [writing-for-agents](https://github.com/mattpocock/skills/tree/main/skills/productivity/writing-for-agents): context pointers, checkable completion criteria, leading words, and a no-op pass on every sentence.
