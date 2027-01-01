# pstack

> **Retired:** This fork is no longer maintained. My actively maintained agent skills are in [theoklitosBam7/skills](https://github.com/theoklitosBam7/skills). That repository is a separate collection of reusable skills, not a drop-in replacement for the full pstack workflow. The documentation and releases below are preserved for reference and existing pinned installs. For the original Cursor plugin, see [upstream pstack](https://github.com/cursor/plugins/tree/main/pstack).

> **this is `pstack-portable`**, a standalone, harness-agnostic fork of the [`pstack`](https://github.com/cursor/plugins/tree/main/pstack) cursor plugin. the port keeps the upstream voice, adds the [`harness`](./skills/harness/SKILL.md) skill, and uses harness-neutral wording. the original stays a pristine cursor plugin upstream.

i'm [poteto](https://x.com/poteto). i'm not a president or ceo, but i've worked with millions of lines of code at Meta, Netflix, and Cursor. i'm also on the react core team where i help build and maintain react compiler.

there's a growing sense that ai writes too much slop code. i agree. i don't want to ship like a team of twenty slop artists. throughput without quality is not a goal i aspire to. if you want to go fast, go deep first. 

**pstack is my answer.** these are the same skills i use every day to ship high quality code at Cursor. they turn your agent into a real engineering team. the goal is not to maximize loc, in fact it's the opposite. pstack helps you write less, but higher quality code.

**pstack gives you fearless parallelism.** when you can go deep on one agent and trust it to write good, verifiable code, you can parallelize with confidence. start multiple agents up with `poteto-mode` and trust that they'll apply rigorous engineering principles to their work.

**use any model.** every frontier model has strengths and weaknesses. many of my skills run multi-model workflows to take advantage of those differences.

fork it. improve it. make it yours. PRs are welcome! 

## install

the skills are harness agnostic and run on claude code, codex, opencode, amp, pi, goose, droid, crush, and [github copilot cli](./skills/harness/references/copilot-cli.md).

the official skills cli is the quickest way:

```bash
npx skills@latest add theoklitosBam7/pstack-portable
```

it finds every SKILL.md in this repo, asks which ones to install and for which agents, and symlinks them into each agent's skill directory. add `-g` to install user-level, `-s '*'` to take every skill without prompting, and `-y` to skip the remaining prompts. to install from a branch or tag instead of the default branch, pin a ref with a fragment: `npx skills@latest add theoklitosBam7/pstack-portable#<ref>`. later, `npx skills update` pulls new versions.

install all of them, not a subset. `poteto-mode` routes to the other skills by name, and a missing one breaks a step.

or symlink a checkout yourself. put this repo somewhere stable and run:

```bash
mkdir -p ~/.agents/skills && ln -sfn /path/to/pstack-portable/skills/* ~/.agents/skills/
```

a name collision fails silently. if `~/.agents/skills/how` already holds a real directory from another skills provider, `ln -sfn` exits 0 and links the pstack source inside it, leaving `~/.agents/skills/how/how`. the other copy keeps winning and pstack's skill never loads. remove or move the real directory first, then rerun. `find ~/.agents/skills -mindepth 2 -type l` lists strays from earlier runs.

the source path has to be absolute. ln stores the source text as-is as the link's target, so a relative source like `skills/*` resolves against the link's own directory and ends up dangling.

keep the checkout intact when using symlinks. skills reference their own files and each other by relative path. if you install manual copies instead, copy every skill directory together and refresh the copies after checkout changes. the project-local `verify-pstack` doctor checks that manual copies match the checkout; a stale Skills CLI lock remains a warning.

on github copilot cli, the shared `~/.agents/skills/` directory works with the same install command. run `copilot skill list` to check discovery. setup uses `~/.copilot/copilot-instructions.md` for the models-config instruction, or `$COPILOT_HOME/copilot-instructions.md` when `COPILOT_HOME` is set.

on cursor, install the original plugin instead: `/add-plugin pstack`.

run [`/setup-pstack`](./skills/setup-pstack/SKILL.md) once inside each agent harness you use. it detects the harness, lists the models you can spawn there, and writes your role choices and reasoning budget to `~/.config/pstack/<harness>/models`. `<harness>` is the adapter name, such as `codex` or `pi`. each harness reads only its own config. the old shared `~/.config/pstack/models` file is ignored and left untouched; run setup in each harness to save new choices. [step 6](./skills/setup-pstack/SKILL.md#6-write-the-config) adds an instruction to read that config before selecting models for pstack roles. it uses the exact user-level file named in your [harness adapter](./skills/harness/references/), so the instruction applies across projects. on cursor, setup also writes the same role mappings to `~/.cursor/rules/pstack-models.mdc` with `alwaysApply: true`. the [`harness`](./skills/harness/SKILL.md) skill maps pstack's operations onto each harness and carries the fallback rules when a harness lacks subagents, per-model routing, or readable transcripts. skills never skip a step silently, they substitute and say so.

## upstream sync

forked from [`cursor/plugins`](https://github.com/cursor/plugins) at commit `bdf7aa3` (pstack `0.14.3`), tagged `upstream-pstack-0.14.3` here. the first sync covered upstream commit `93b00b8` (pstack `0.14.8`), tagged `upstream-pstack-0.14.8` here at commit `c1a9bcb`. the next sync covered upstream commit `e43c7ee` (pstack `0.15.9`). the next covered `ae5650f` (`0.15.36`). the current port targets upstream commit `bf0c7cd` (pstack `0.15.42`). the remote `upstream` points at the marketplace repo. the portable release version stays independent of the upstream one.

the `0.14.8` sync ports the forge-neutral pr workflows: github cli (`gh`) by default, the optional origin cli when its `origin` executable can resolve the repository (a separate cli, not the git remote named `origin`), base-branch stacks instead of graphite, and bottom-up merging. it also ports the regression lane and dual-sided perf gates, the fable 5.1 model defaults (ported as role intent; the concrete cursor slugs live in the cursor adapter), the typescript schema-over-guards guidance, and `disable-model-invocation` on `how` and `why`. intentional exclusions: the `make-bot-ui` skill, which needs cursor routines services this port does not assume, the marketplace logo and plugin manifest, the `paths` activation field, which no supported harness honors, and `disable-model-invocation` on `unslop` and `typescript-best-practices`, which stay automatic.

the `0.15.9` sync adds `/correct`, `/benchmark-checklist`, and three principles: attack the premise, test behavior rather than implementation, and explain the number. It removes critique mode from `/how` and adds a configurable reasoning budget. It updates the architecture, review, performance, autopilot, and orchestration workflows. That sync used Grok 4.7 for code and Opus 5.5 for judgment, with Sol in the Cursor review panels. This fork maps model, wake, persona, and forge operations through the active harness. The Cursor plugin manifest and marketplace packaging remain excluded.

the `0.15.36` port adds `/in-your-own-words`, `/sharpen`, the formal verification skill generators, `/ketchup`, and `/ketchup-video`. it updates orchestration, review and shipping workflows, the PR watcher, and the worktree audit. `/poteto-help` and `/statechart` are intentionally excluded. a file-by-file upstream parity review checked the port against `0.15.36`.

the `0.15.42` sync cuts `/why` and `/how` to one short file each. `/why` now answers from the record, reading the commits and PR discussions behind the target and each later change, instead of fanning out to MCP investigators. `/how` starts one read-only subagent that explores and explains in one pass. `/poteto-mode` and the build playbooks trace code directly instead of routing through `/how`, and `/sharpen` asks the rewritten prompt to prototype any choice an experiment can settle. it moves the Cursor defaults to Fable 5.2, Opus 5.5, and Gemini 4 Carbon, and adds a Cursor-only migration that replaces the exact old defaults and keeps every other value. other harnesses keep their defaults. this fork keeps its absolute reasoning budget rather than upstream's per-role step delta, so the Cursor per-role effort applies only before `/setup-pstack` writes a config. `/poteto-help` and `/statechart` remain excluded. the retired `how` and `why` role lines now warn instead of failing the verifier.

to port an upstream change:

```bash
git fetch upstream
git diff --relative=pstack <old-sha> <new-sha> -- pstack
```

replay the edit at this repo's root. the [`harness`](./skills/harness/SKILL.md) skill and the neutral wording are ours; don't let a replay reintroduce cursor-specific tool calls or paths.

two skills are renamed locally: `skills/tdd` is `skills/pstack-tdd`, and `skills/teach` is `skills/pstack-teach`. the names dodge collisions with [mattpocock/skills](https://github.com/mattpocock/skills), which installs same-named skills into the same `~/.agents/skills` directory. replay upstream `tdd` or `teach` edits into the renamed directories.

the selective port of [upstream #1422](https://github.com/cursor/plugins/pull/1422) adds Eval controls and `/no-prose`. a separate port of [upstream #1249](https://github.com/cursor/plugins/pull/1249) adds the [shared worker kickoff](./skills/poteto-mode/worker.md). the full-sync baseline, model routing, and planning and review workflows are unchanged.

## get started

two steps:

1. run [`/setup-pstack`](./skills/setup-pstack/SKILL.md) and choose which models you want.
2. use [`/poteto-mode`](./skills/poteto-mode/SKILL.md) whenever you're doing anything that requires rigor.

new here? the [pstack guide](./docs/guide/README.md) walks you through a first real task, from setup and prompting through verification and overnight runs.

that's it. the other skills are situational; the mode skill uses them for you as needed. out of the box the mode splits work by model role: code work uses the code role, prose and judgment use the judgment role, and small mechanical edits use the fast role. on cursor, code, prose, and judgment default to opus 5.5, and the hardest work defaults to fable 5.2. review panels use fable 5.2, opus 5.5, and gemini 4 carbon. other harnesses resolve the same roles through their adapter defaults. [`/setup-pstack`](./skills/setup-pstack/SKILL.md) detects your models and overrides any of it.

## usage

use [`/poteto-mode`](./skills/poteto-mode/SKILL.md) at the start of a task. it reads your request, picks from a set of playbooks, and runs the other skills as the steps need them.

### just use [`/poteto-mode`](./skills/poteto-mode/SKILL.md)

this skill is the main shortcut. i use it whenever i need the agent to do rigorous engineering work. it comes with twenty-three playbooks:

```
/poteto-mode this pr has a subtle bug where the scroll drifts every 750ms even when idle. repro
first, then fix and verify.
```

```
/poteto-mode i'm going to bed. land the stack even if ci flakes. i want everything merged by
morning.
```

<details>
<summary>the twenty-three playbooks</summary>

| playbook | for |
|---|---|
| [investigation](./skills/poteto-mode/playbooks/investigation.md) | a read-only question. how does x work, why was y built this way, are we sure. |
| [bug fix](./skills/poteto-mode/playbooks/bug-fix.md) | reproduce a defect, root-cause it, and fix with runtime evidence. |
| [perf](./skills/poteto-mode/playbooks/perf-issue.md) | trace a measured slowness and improve it against a baseline. |
| [hillclimb](./skills/poteto-mode/playbooks/hillclimb.md) | sustained, scientific improvement of one metric against a target, looping hypotheses with before/after measurement and one commit per accepted win. |
| [runtime forensics](./skills/poteto-mode/playbooks/runtime-forensics.md) | diagnose a live symptom (leak, idle-cpu spin, glitch) from instrumentation. |
| [trace forensics](./skills/poteto-mode/playbooks/trace-forensics.md) | diagnose a captured profiling artifact (cpuprofile, trace, spindump, heap snapshot). |
| [feature](./skills/poteto-mode/playbooks/feature.md) | new or changed behavior, built from a named data shape. |
| [refactoring](./skills/poteto-mode/playbooks/refactoring.md) | a behavior-preserving change to structure or shape. |
| [prototype](./skills/poteto-mode/playbooks/prototype.md) | a throwaway sketch to make a design or behavioral decision cheaply, or to settle an empirical fork by observing it. |
| [visual parity](./skills/poteto-mode/playbooks/visual-parity.md) | pixel-exact ui equivalence between two implementations. |
| [authoring a skill](./skills/poteto-mode/playbooks/authoring-a-skill.md) | writing or editing a SKILL.md. |
| [eval](./skills/poteto-mode/playbooks/eval.md) | test how a skill or prompt change affects agent behavior, blinded. |
| [babysit](./skills/poteto-mode/playbooks/babysit.md) | drive a pr or a stack to merge-ready: conflicts, review threads, ci. |
| [shipping](./skills/poteto-mode/playbooks/shipping.md) | independently verify a green stack, then land the contiguous verified run bottom-up through github by default or origin when available. |
| [autonomous run](./skills/poteto-mode/playbooks/autonomous-run.md) | drive a long task to completion without stopping. |
| [orchestrate](./skills/poteto-mode/playbooks/orchestrate.md) | a standing project handed to one coordinator chat: multi-day, many stacked prs, fleets of subagents. |
| [autopilot-full](./skills/poteto-mode/playbooks/autopilot-full.md) | run independent prs to merged with one owner per pr. a swarm verifies each code-ready head, and every later patch change gets a fresh check. |
| [autopilot-stack](./skills/poteto-mode/playbooks/autopilot-stack.md) | build and verify PRs for the operator to review and land. dependent PRs form base-branch stacks; independent PRs target trunk. |
| [session pickup](./skills/poteto-mode/playbooks/session-pickup.md) | resume or take over a prior agent's in-flight work. |
| [pause safely](./skills/poteto-mode/playbooks/pause-safely.md) | suspend in-flight work cleanly so it can be resumed later. |
| [multi-phase plan](./skills/poteto-mode/playbooks/multi-phase-plan.md) | work that spans phases or stacked PRs. |
| [worktree cleanup](./skills/poteto-mode/playbooks/worktree-cleanup.md) | reclaim disk by pruning merged or abandoned worktrees and stale ios simulators, safety-gated. |
| [opening a PR](./skills/poteto-mode/playbooks/opening-a-pr.md) | prepare a focused PR at the end of another playbook. |

</details>

when invoked it:

1. opens a todo list. the first item is reading the inline principles index in the skill.
2. matches your task to a [playbook](./skills/poteto-mode/playbooks/) and copies the steps in verbatim.
3. routes to the other skills as the steps fire.
4. writes unslopped replies framed for the consumer and the maintainer.

the full rules and playbooks live in [`skills/poteto-mode/SKILL.md`](./skills/poteto-mode/SKILL.md).

on cursor, pick [`/poteto-mode`](./skills/poteto-mode/SKILL.md) from the `/` menu before typing your task to attach it to the message. to keep it in context across turns, press option+enter (mac) or alt+enter (windows) instead of enter. this creates a [custom mode](https://cursor.com/docs/skills#using-a-skill-as-a-custom-mode) in the agents window or cli. plain enter attaches the skill to one message only. other harnesses may handle skill persistence differently.

[`/poteto-mode`](./skills/poteto-mode/SKILL.md) pairs with your harness's loop or wake mechanism when it has one. on cursor that's the `/loop` command, and you can make it work for many hours without sacrificing rigor.

## skills

[`/poteto-mode`](./skills/poteto-mode/SKILL.md) runs most of these for you when a step needs them (`why`, `architect`, `arena`, `swarm`, `interrogate`, `benchmark-checklist`, `unslop`, `no-comments`, `technical-writing`, `pstack-tdd`, and the principles). the table below is for when you want one directly:

```
/how do we cancel runs? do we have an n+1 when we look up every run to cancel?
```

```
/interrogate review this pr.
```

<details>
<summary>all skills</summary>

| skill | use it when |
|---|---|
| [`/poteto-mode`](./skills/poteto-mode/SKILL.md) | default entry point for any non-trivial task. |
| [`/how`](./skills/how/SKILL.md) | you want a walkthrough of how a subsystem works. |
| [`/in-your-own-words`](./skills/in-your-own-words/SKILL.md) | you want the agent to restate your goals and the problem. |
| [`/sharpen`](./skills/sharpen/SKILL.md) | you want a deeper prompt that considers professional methods and an outside check. the rewrite asks the agent to prototype any choice an experiment can settle and leaves product and preference choices to you. it returns the rewrite without doing the task. |
| [`/why`](./skills/why/SKILL.md) | you want to know why something was built this way. answers from the record: the commits and PR discussions that introduced it and each later change, plus other sources when that trail is thin. cites what the authors wrote, marks its own inferences, and says what the record does not answer. |
| [`/recall`](./skills/recall/SKILL.md) | you're starting or resuming work and want your recent context on a topic rebuilt from your own chat history and the shared record, handed back as a tight current-state brief. |
| [`/blast-radius`](./skills/blast-radius/SKILL.md) | you have a small-looking change and want to know what else it could break, with the one fact it's safe because of proven by running code, not asserted. |
| [`/benchmark-checklist`](./skills/benchmark-checklist/SKILL.md) | you ran a benchmark or measured a speedup or regression and need to check what the number proves. |
| [`/correct`](./skills/correct/SKILL.md) | agents repeat the same mistakes in a repo and you want to prevent them with code or checks. |
| [`/architect`](./skills/architect/SKILL.md) | you're about to write code that crosses a function boundary and want the caller's usage, types, and module shape settled first. |
| [`/arena`](./skills/arena/SKILL.md) | you want N parallel attempts at the same thing, then to grab the best parts of each. |
| [`/swarm`](./skills/swarm/SKILL.md) | you want N parallel workers across different slices or races, then one aggregated report. |
| [`/interrogate`](./skills/interrogate/SKILL.md) | you have a diff and want different models to try to break it, keeping only findings a run proves. |
| [`/automate-me`](./skills/automate-me/SKILL.md) | you want your own `-mode` skill, drafted from how you've actually worked. |
| [`/setup-pstack`](./skills/setup-pstack/SKILL.md) | you want to choose models and a reasoning budget for pstack roles. detects available models and writes `~/.config/pstack/<harness>/models`. |
| [`/harness`](./skills/harness/SKILL.md) | you're using pstack outside cursor, or a step needs something your agent can't do, like spawning helper agents, picking a model per job, or reading old chats. it reworks the step with what you have and says what it swapped. |
| [`/reflect`](./skills/reflect/SKILL.md) | a long task landed and you want the recipe captured as a skill edit. |
| [`/pstack-teach`](./skills/pstack-teach/SKILL.md) | you want to actually understand a change or subsystem, not a summary of it. runs how + why and weaves one plain explanation, built up diagram by diagram. |
| [`/pstack-tdd`](./skills/pstack-tdd/SKILL.md) | you're fixing a bug and there's a cheap local test path. write the failing test first, then the fix. |
| [`/no-comments`](./skills/no-comments/SKILL.md) | strip comments before review; spawns Comment Sicko, fixes accepted findings, offers encodings for claimed constraints. |
| [`/no-prose`](./skills/no-prose/SKILL.md) | audit agent instructions, turn enforceable rules into checks, and test which prose still helps. |
| [`/typescript-best-practices`](./skills/typescript-best-practices/SKILL.md) | you're reading or editing typescript. grounds the type-system-discipline principle in syntax. |
| [`/figure-it-out`](./skills/figure-it-out/SKILL.md) | no bundled playbook fits. designs a rigorous, auditable playbook for the task. |
| [`/show-me-your-work`](./skills/show-me-your-work/SKILL.md) | you want a reviewable decision trail. logs decisions to a tsv you can commit. |
| [`/create-verification-skill`](./skills/create-verification-skill/SKILL.md) | your project has no scripted way to prove app behavior. generates a project-local verify skill with a feature map, for any language or platform. |
| [`/maintain-verification-skill`](./skills/maintain-verification-skill/SKILL.md) | your verify skill's feature map has drifted from the app. source wave + one live pass, at most one PR of proven corrections. |
| [`/create-formal-verification-skill`](./skills/create-formal-verification-skill/SKILL.md) | tests cannot reach the case that breaks a race, retry, state machine, parser, or unsafe code. checks a property and generates a project-local skill to recheck it. |
| [`/maintain-formal-verification-skill`](./skills/maintain-formal-verification-skill/SKILL.md) | code covered by formal verification has changed. updates and reruns the checks, and distinguishes verification drift from code bugs. |
| [`/ketchup`](./skills/ketchup/SKILL.md) | you want a plain-language catch-up on this chat, with each item waiting on you described well enough to decide. |
| [`/ketchup-video`](./skills/ketchup-video/SKILL.md) | you want the catch-up as a short subtitled video, with decisions listed as text. |
| [`/unslop`](./skills/unslop/SKILL.md) | you're cleaning up writing. removes AI tells. |
| [`/bro`](./skills/bro/SKILL.md) | you want the last message restated in plain human language, no jargon. |
| [`/technical-writing`](./skills/technical-writing/SKILL.md) | layered doc standard (Diátaxis + Google developer style + STE + Global English) for docs, RFCs, readmes, PR descriptions, commit messages. |

</details>

### examples

mostly i type [`/poteto-mode`](./skills/poteto-mode/SKILL.md) at the start of a task and let it route to a playbook. the other skills fire as the steps need them. a few i reach for directly.

<details>
<summary>all the examples</summary>

```
bug fix:           /poteto-mode this pr has a subtle bug where the scroll drifts every 750ms even
                   when idle. repro first, then fix and verify.
perf:              /poteto-mode a big list takes a second or two to load even though we virtualize.
                   run a cpu trace and tell me why.
feature:           /poteto-mode build a small feature behind a feature flag. verify it really works.
prototype:         /poteto-mode build two prototypes of the markdown renderer so we can compare.
                   spawn an agent for each.
multi-phase:       /poteto-mode open source these skills as a plugin. nothing internal leaks, work
                   in a temp dir, show me the dependency graph first.
overnight run:     /poteto-mode i'm going to bed. land the stack even if ci flakes. i want
                   everything merged by morning.
babysit:           /poteto-mode check on pr 123. anything outstanding?
visual parity:     /poteto-mode the row spacing is too tall when this flag is on. the second image
                   is correct. repro and fix until it matches.
figure it out:     /poteto-mode i'm stepping away. migrate every caller from the synchronous store
                   to the new async one, keeping behavior identical. i want to trust it was done
                   right when i'm back.
how:               /how do we cancel runs? do we have an n+1 when we look up every run to cancel?
why:               /why is this feature flag not on yet?
architect:         design this instrumentation to be high signal with no false positives. /architect
                   this first.
arena:             /arena take my prompt to the arena verbatim. i want to compare their proposals
                   with yours.
swarm:             /swarm check every package under packages/ against its check.sh. one worker per
                   package. one report.
interrogate:       /interrogate review this pr.
pstack-tdd:        /pstack-tdd implement
unslop:            can we unslop and tighten the new changes?
reflect:           /reflect that took too long. capture what we learned so the next run doesn't
                   repeat it.
show-me-your-work: /show-me-your-work keep a decision trail i can review when i'm back.
automate-me:       /automate-me
```

</details>

## the `poteto-agent` and Comment Sicko subagents

[`/poteto-mode`](./skills/poteto-mode/SKILL.md) runs in the chat that receives it. that chat owns the playbook, the todo list, and subagent spawns.

pstack ships [`poteto-agent`](./agents/poteto-agent.md) as the wrapper for delegates spawned during a run, not for running the playbook itself. it reads `poteto-mode` in full, including its inline principles index, before doing any work. on cursor, use `subagent_type: "poteto-agent"`; substituting `generalPurpose` skips that read. on other harnesses, the [`harness`](./skills/harness/SKILL.md) skill's persona operation installs or inlines the same file.

pstack also ships [Comment Sicko](./agents/comment-sicko.md), a read-only comment reviewer. usually invoke it through [`/no-comments`](./skills/no-comments/SKILL.md), not directly.

## principles

twenty-four short skills, one principle each. `poteto-mode` indexes them inline and reads that index at task start. the standalone files are there so other skills can reference a principle by name, and so the index can point at the full rule for each.

<details>
<summary>all twenty-four principles</summary>

| principle | group | rule |
|---|---|---|
| [laziness-protocol](./skills/principle-laziness-protocol/SKILL.md) | core | Bias toward deletion and the smallest change that solves the problem. |
| [foundational-thinking](./skills/principle-foundational-thinking/SKILL.md) | core | Apply before writing logic: choosing core types and data structures, sequencing scaffold-vs-feature work, asking what concurrent actors share. Get the data structures right so downstream code becomes obvious. |
| [redesign-from-first-principles](./skills/principle-redesign-from-first-principles/SKILL.md) | core | Redesign as if the requirement had been a foundational assumption from day one, instead of bolting it on. |
| [attack-the-premise](./skills/principle-attack-the-premise/SKILL.md) | core | When two or more fixes that share a premise fail the same gate, write the premise down and test it directly before another fix. |
| [subtract-before-you-add](./skills/principle-subtract-before-you-add/SKILL.md) | core | Remove dead weight, redundant validators, and stub references first, then build on the simpler base. |
| [minimize-reader-load](./skills/principle-minimize-reader-load/SKILL.md) | core | Count layers between question and answer, and hidden state in the reader's head; collapse one-caller wrappers and shrink mutable scope. |
| [outcome-oriented-execution](./skills/principle-outcome-oriented-execution/SKILL.md) | core | Apply during planned rewrites and migrations with explicit phase boundaries. Converge on the target architecture; don't preserve smooth intermediate states with throwaway compatibility code. |
| [experience-first](./skills/principle-experience-first/SKILL.md) | core | Choose user delight over implementation convenience; ship fewer polished features over more rough ones. |
| [exhaust-the-design-space](./skills/principle-exhaust-the-design-space/SKILL.md) | core | Build 2-3 competing prototypes and compare side by side before committing. |
| [build-the-lever](./skills/principle-build-the-lever/SKILL.md) | core | Apply to any non-trivial work, not just bulk work: edits, migrations, analyses, checks. Build the tool that does it or proves it (codemod, script, generator, or a skill your subagents follow) instead of working by hand. The tool is the artifact a reviewer can rerun. |
| [model-the-domain](./skills/principle-model-the-domain/SKILL.md) | architecture | Encode the domain in a structure instead of scattered conditionals. |
| [boundary-discipline](./skills/principle-boundary-discipline/SKILL.md) | architecture | Concentrate guards at system boundaries (CLI, config, network, external APIs); trust internal types and keep business logic in pure functions. |
| [type-system-discipline](./skills/principle-type-system-discipline/SKILL.md) | architecture | Make illegal states unrepresentable, brand semantic primitives, parse external data at boundaries, exhaust variants, derive from authoritative schemas. |
| [make-operations-idempotent](./skills/principle-make-operations-idempotent/SKILL.md) | architecture | Converge to the same end state regardless of partial prior runs. |
| [migrate-callers-then-delete-legacy-apis](./skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md) | architecture | Migrate callers and delete the old API in the same wave instead of preserving compatibility layers. |
| [separate-before-serializing-shared-state](./skills/principle-separate-before-serializing-shared-state/SKILL.md) | architecture | Eliminate the sharing first; serialize structurally only when one shared writer is a real invariant. |
| [prove-it-works](./skills/principle-prove-it-works/SKILL.md) | verification | Apply after completing a task, before declaring done. Verify against the real artifact (run the feature, read the actual value, inspect the diff), not a proxy, self-report, or 'it compiles.'. |
| [fix-root-causes](./skills/principle-fix-root-causes/SKILL.md) | verification | Trace each symptom back to the first place the system went wrong and fix it there. A guard is a fix only when the state it handles is legitimate. |
| [sequence-verifiable-units](./skills/principle-sequence-verifiable-units/SKILL.md) | verification | Apply to multi-step work (sweeps, migrations, runs of similar edits) and to how you stack commits and PRs. Break work into small units that each end in a verifiable state, check each before the next, and order delivery so the sequence proves itself to a reviewer. |
| [test-behavior-not-implementation](./skills/principle-test-behavior-not-implementation/SKILL.md) | verification | Assert what users can observe, so the test fails when behavior breaks and keeps passing when only internals change. |
| [explain-the-number](./skills/principle-explain-the-number/SKILL.md) | verification | Before trusting or reporting a measurement, name its limiter and rule out other work or noise. |
| [guard-the-context-window](./skills/principle-guard-the-context-window/SKILL.md) | delegation | Route bulk to subagents; keep summaries in the main thread, not raw payloads. |
| [never-block-on-the-human](./skills/principle-never-block-on-the-human/SKILL.md) | delegation | Proceed, present the result, let the human course-correct after the fact; reserve confirmation for irreversible actions. |
| [encode-lessons-in-structure](./skills/principle-encode-lessons-in-structure/SKILL.md) | meta | Encode the rule as a lint, metadata flag, runtime check, or script instead of more text. |

</details>

## not shipped here

a few things `poteto-mode` references but doesn't bundle:

- `/deslop` and the `deslop` skill ship in the `cursor-team-kit` plugin.
- `control-cli` (for CLIs and TUIs) and `control-ui` (for browser, Electron, web) ship in `cursor-team-kit` too.
- `/create-skill` is a cursor built-in. cursor also ships a built-in `/autopilot` that watches a pr. inside `poteto-mode`, pr-status requests go to the [babysit playbook](./skills/poteto-mode/playbooks/babysit.md) instead.

install `cursor-team-kit` alongside pstack if you want the full set.

## why are there no planning skills?

cursor already has a good plan mode that works well with pstack. but personally, i don't believe in planning. the best spec is code. if you do want to make a plan, [`/poteto-mode`](./skills/poteto-mode/SKILL.md) covers it, but it's not a default. 

## make it yours

`poteto-mode` is my style. you may not want exactly that.

type [`/automate-me`](./skills/automate-me/SKILL.md). it mines your recent transcripts, drafts a `<your-name>-mode` skill from how you've actually worked, and routes through pstack underneath. you keep pstack as the base and end up with your own routing skill alongside `poteto-mode`.

models are configurable too. type [`/setup-pstack`](./skills/setup-pstack/SKILL.md). it detects the models you have access to and saves the role-to-model mappings in `~/.config/pstack/<harness>/models`. [step 6](./skills/setup-pstack/SKILL.md#6-write-the-config) makes those choices available to later sessions across projects. roles without a configured value use the defaults described in the harness skill.

## automations

pstack also ships a dormant [benny automation pack](./automations/benny/). benny triages slack issue reports, then reproduces and fixes confirmed bugs with real ui evidence. its files are not registered as slash skills.

to set it up, point cursor at [`FOR_AGENTS.md`](./automations/benny/FOR_AGENTS.md). setup copies the pack into the target repository at `.cursor/automations/benny/`, enables pstack there for shared skills, and keeps user configuration outside the copied pack. benny runs on cursor automations, so it is cursor-only.

## license

MIT
