### Eval

**You own the experiment design. Plan, blind, run, synthesize.** Skip a full eval for mechanical fixes. Use controls that could change the decision.

**Non-negotiables for blinding:**

- No `eval`, `test`, `judge`, `experiment`, `rubric`, `score`, `compare`, `benchmark`, `candidate`, or `arena` in any directory, file, or prompt the candidate sees.
- The candidate prompt looks like an organic user request. State the goal, not the meta.
- No chain-eliciting cues. Don't ask the candidate to list which skills, principles, or files they applied. Ask for design notes generally and grade chain-following from code shape, not self-report.
- Sanitize directory and slug names. Use project-shaped names a user might pick.
- Don't tell the candidate other candidates exist.
- The judge can know it's judging but sees outputs by sanitized label only, never by model name.
- Comparing two variants: one judge scores both sets in a single pass on one scale, blind to which set each came from. For pairwise judgments, reverse the order on a second pass, count order flips as ties, and check whether the judge simply favors longer outputs.

**Steps:**

1. **Frame and preregister.** Before running, freeze the variants, tasks, checks, exclusion rule, and threshold for adoption. Pair each variant with an unchanged control on the same task and model. Add an unrelated task as a negative control when an edit might over-trigger. For multi-part changes, test a minimal subset or leave one part out at a time. Define deterministic checks first. Hold them back from candidates along with any 3-6 criterion rubric for subjective grading.
2. **Set up sanitized environments.** Per-candidate working dir with the variant in place. Plant any context an organic task would have: a project skeleton, the skills the candidate would naturally read.
3. **Author organic prompts.** Use what a user would type. Keep prompts identical within each task and model pair. Pilot the baseline to catch tasks everyone passes or fails before spending more runs.
4. **Run isolated candidates** via the **arena** skill's Phase B and the active **harness** adapter. Keep model and effort settings constant within each pair. Use at least two fresh trials per task, model, and variant when run-to-run variance could flip the verdict. Report the spread or pass count, and call gaps within the observed noise inconclusive. Record harness fallbacks. If a fallback cannot keep runs isolated, do not claim a blinded comparison.
5. **Grade with deterministic checks first.** If the checks decide the outcome, skip the judge. Otherwise use a blinded judge from a different model family via the **arena** skill's Phase C. Give the judge sanitized artifacts and the rubric, never the model or variant names. Report any model-routing fallback.
6. **Check transcripts for adherence and contamination.** Use the **harness** skill's find-transcripts operation and stay within the active workspace. Confirm which files candidates opened and whether they read sibling variants, history containing other variants, or other runs. If transcripts are unavailable, say what you could not verify and grade only the available evidence. Report results for all assigned runs, including dropouts and non-adherence, before any breakdown limited to runs that followed the protocol.
7. **Read every candidate output yourself** end to end. Compare to the judge's verdict. Disagreement means a model is biased or the rubric is ambiguous. Synthesize.

**Reply:** variants and controls, checks and rubric, trial results and spread, any contamination or verification limits, blinded examples when human judgment matters, and a recommendation to adopt, trim, or reject the variant.
