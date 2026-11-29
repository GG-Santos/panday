# Panday Create post-repair focused comparison — blinded grade revision 2

## Question and scope

Does Panday Create produce a useful reusable skill for the declared `create-normal` task, compared with the ordinary Codex baseline and capability-matched authoring references? The compared Panday tree is `7f5d94aa36590bff4201d76e163d58440f98750b4205ed64d70dd7dd2fa41028`; its `SKILL.md` hash is `cfb3fa65bf3bc9bba4064752f5fb9847db5ae19b9af1853142ab512c1cf3c5e7`. Runs used Codex CLI `0.169.0-alpha.11.1`, model `gpt-6.1-sol`/low, forced skill activation, isolated workspaces, and hid the `panday` command from the task process. The fixed prompt and supplied examples were shared across arms.

This is one normal creation task only. The baseline was run five times and reused for comparisons with Panday Create, local `skill-creator`, Anthropic `skill-creator`, and Superpowers `writing-skills`. Each reference comparison therefore has paired outputs by repetition, but the four comparisons share baseline outputs and are correlated across arms.

## Run completion and efficiency

| Arm | Completed / planned | Mean seconds (sample SD) | Mean tokens (sample SD) |
|---|---:|---:|---:|
| Codex baseline | 5 / 5 | 259.2 (234.0) | 348,736 (176,021) |
| Panday Create | 5 / 5 | 112.6 (7.7) | 216,482 (22,643) |
| Local skill-creator | 5 / 5 | 137.6 (14.2) | 328,662 (38,778) |
| Anthropic skill-creator | 5 / 5 | 85.8 (3.5) | 206,741 (17,012) |
| Superpowers writing-skills | 2 / 5 | 140.2 (3.3) | 654,181 (115,331) |

The three incomplete Superpowers attempts failed when automatic approval review rejected execution after the workspace spend cap was reached. They remain in the run records and were not replaced. Superpowers efficiency describes only two successful runs. The unusually high baseline duration variance includes one 674-second run. Currency cost is unavailable.

## Blind grading

Revision 1 is preserved but excluded: its grading bundle omitted captured output files referenced by several final responses and did not enforce a complete assertion-level response schema. Revision 2 contains all captured generated files, neutral randomized side labels, independent pair ordering, and separately stored unblinding maps. A scan found no treatment names in either grader's pair IDs, file paths, or supplied output text. Both graders received the same 17 pairs: five each for Panday, local, and Anthropic, and two for Superpowers.

Two separately prompted graders using `gpt-6.1-sol` and `gpt-6.1-terra`/low each completed one read-only grading call. They graded the two stated outcome assertions only: extracting the repeatable workflow/unmet need, and producing a candidate with a clear trigger/output/limits/relevant evals. Both returned all 17 pair IDs and all required grades. They agreed on assertion verdicts for 68/68 matched side-and-criterion judgments (all were passes). Pairwise preference agreed on 16/17 cases (94.1%). These models are separately prompted but share a model family, so agreement is not fully independent human replication.

| Treatment vs baseline | Treatment preferred | Baseline preferred | Tie | Completed pairs per grader |
|---|---:|---:|---:|---:|
| Panday Create | 0 | 0 | 10 | 5 |
| Local skill-creator | 0 | 0 | 10 | 5 |
| Anthropic skill-creator | 0 | 1 | 9 | 5 |
| Superpowers writing-skills | 0 | 0 | 4 | 2 |

Both graders marked every output pass on both broad outcome assertions. The rubric therefore did not discriminate among the candidate artifacts; preferences were ties except for one baseline preference against Anthropic in one grader's judgment. No treatment win was observed. This comparison is **inconclusive** about relative quality and does not support a superiority claim.

## Deterministic strict package check

The exact candidate package from every completed run was separately checked with the local skill-creator's Codex-target validator in strict mode. This checks package structure and eval format, not task effectiveness.

| Arm | Strict passes / assessed | Findings |
|---|---:|---|
| Codex baseline | 0 / 5 | Each lacks `evals/evals.json`; optional OpenAI UI metadata warning also present. |
| Panday Create | 0 / 5 | Zero errors, but each has the optional `agents/openai.yaml` warning, which strict mode promotes to failure. |
| Local skill-creator | 5 / 5 | No findings. |
| Anthropic skill-creator | 0 / 5 | Eval manifest version/identity/scenario errors; optional OpenAI UI metadata warning. |
| Superpowers writing-skills | 0 / 2 | Eval schema/identity errors and optional OpenAI UI metadata warning. Three failed runs were not assessed. |

Panday's five candidates passed its own data-only package checker with zero findings, but failed the strict Codex gate solely because the generated candidates omitted optional UI metadata. The contrast with the local reference shows a concrete Create workflow gap: an optional metadata warning can still prevent strict release acceptance. This should be addressed and retested against a new Create fingerprint; these results remain bound to the fingerprint above.

## Decision and limitations

The post-repair validator fix works on the Panday checker's own supported structural contract, but the candidate artifacts do not pass strict Codex validation. The two broad artifact assertions are too easy for all arms and yield no quality separation. No superiority or adoption claim is warranted. Keep Panday Create in development, add a regression for strict target-host validation and optional metadata, and rerun the normal comparison against the repaired fingerprint. Natural routing, author-inaccessible holdouts, other Create cases, process-safety behavior, and end-to-end lifecycle handoffs were not tested here.

Raw run outputs and original failed attempts are in the arm folders. Revised blind bundles, unblinding key, both grade results, event traces, and token usage are in `blind-grading/revision-2/`. Machine-readable counts and raw per-run findings are in `comparison-summary-v2.json` and `quality-checks/target-host-validation.json`.
