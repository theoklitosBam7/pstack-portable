---
name: no-prose
description: "Audit agent-facing prose, move enforceable rules into checks, and test which remaining instructions help. Use for /no-prose."
disable-model-invocation: true
---

# No prose

Audit agent-facing instructions in the requested scope, or the current repository when no narrower scope is named. Leave files unchanged when the operator asks only for an audit.

## Inventory and enforce

1. Find instruction files, rules, skills, and design docs that agents read. Use the active harness to identify its project instruction paths. For a multi-file edit, record byte counts before and after.
2. Classify each claim: already enforced, mechanically enforceable, or requires judgment. Apply [Encode Lessons in Structure](../principle-encode-lessons-in-structure/SKILL.md).
3. For an enforceable rule, prefer a type, lint, test, or runtime check. Prove a real violation fails before removing the instruction it replaces. Keep operational, safety, and policy guardrails until an actual check covers them, and leave rules outside the requested scope alone.
4. Keep always-on instructions short. Put task-specific judgment in on-demand skills or scoped rules. If only concise guardrails remain, stop and say what changed. For an audit, report candidates for enforcement and what should stay without editing or running an experiment.

## Test remaining prose

Use the [Eval playbook](../poteto-mode/playbooks/eval.md) to compare full instructions, domain-only instructions, and a minimal root file without extra instructions. Use one or two representative tasks with deterministic regression checks, three fresh isolated trials per condition, each condition with its own instruction and skill roots, and the same model, effort, prompt, and tool access for paired trials. Before running, decide what improvement justifies keeping the larger text and what regression disqualifies it.

Use the [harness adapter](../harness/SKILL.md) for dispatch and transcript access. Check the effective injected context separately from actual file opens when transcripts are readable, and check contamination. Give the judge standalone sanitized copies in a separate grading context with no path back to the candidates, and counterbalance pairwise judgments. If isolation, injected-context attribution, or required evidence is unavailable, or the judge reached candidate material, state the limit and do not prune on the basis of an inconclusive comparison.

Report scores and spread, check outcomes, and byte counts. Remove only instructions that fail the agreed threshold in a valid comparison. Encode recurring failures as checks rather than adding another instruction.
