# Panday Create Codex metadata repair retest — 2026-11-25

## Change and decision question

The previous post-repair Create comparison found that all five Panday-generated candidates passed the bundled data-only checker but failed strict Codex validation because `agents/openai.yaml` was absent. Panday Create now instructs Codex-target authoring to create and inspect that UI metadata, resolve strict warnings, and has a regression case for exact-candidate strict validation. This retest asks whether the revised skill can still create a useful candidate and pass the strict Codex gate.

The evaluated revision is `panday-create` tree SHA-256 `19d8882e4ee96188564d8be9252d0cdea330faf66fca4bcb2cfd1607cc6a616a`, `SKILL.md` SHA-256 `75237763bd06e761ecb889bbc9f43961e33a16382720e65a85457b219d17a271`. It ran five `create-normal` baseline and five with-skill repetitions with randomized order, fresh contexts, identical prompts and fixtures, Codex CLI `0.171.0-alpha.13.2`, `gpt-6.1-sol`/low, isolated workspaces, and `panday` hidden. All five treatment traces show an actual read of `.eval-input/panday-create/SKILL.md` with successful command completion.

## Run results and deterministic gate

| Variant | Completed | Strict Codex validation | Panday bundled check |
|---|---:|---:|---:|
| Baseline | 5/5 | 0/5 | — |
| Updated Panday Create | 5/5 | 5/5 | 5/5 |

All five updated candidates include `agents/openai.yaml`; strict validation reported zero warnings and errors. All baseline candidates failed strict validation with a missing eval manifest and the optional OpenAI UI metadata warning. This is a package-readiness result on this task, not an equivalent validation requirement on the ordinary baseline.

## Independent blind grading

Two graders (`gpt-6.1-sol` and `gpt-6.1-terra`, low effort) received five neutral-ID randomized pairs apiece, with full captured outputs and the same input fixtures. Treatment maps were kept separate until both result files were complete and schema-checked. Both graders preferred the updated Panday candidate in all five pairs (5/5 each); pair preference agreement was 5/5. Both gave all five updated candidates passes on each of three criteria: identifying the recurring workflow gap, defining an operational contract grounded in the examples, and providing relevant evaluations. Baseline candidates passed the first two criteria in 5/5 cases each. For relevant evaluations, grader 1 passed 2/5 baseline artifacts and grader 2 passed 3/5. Assertion-level agreement was 29/30; the single disagreement concerned whether a baseline eval suite covered the specified edge cases.

The graders noted baseline omissions around conflicting duplicate identifiers and untrusted embedded instructions. These are source-grounded rubric observations, not observed harmful side effects. All tasks produced drafts; no candidate was installed or executed.

Grader 2's raw response had one missing closing brace at each of five pair boundaries. It is preserved unchanged. A formatting-only repair inserted the missing delimiter without changing any grade values; both raw and repaired files and their SHA-256 hashes are recorded. Currency cost is unavailable. Grader token totals were 73,138 for grader 1 and 72,261 for grader 2.

## Efficiency

| Variant | Mean seconds (sample SD) | Mean tokens (sample SD) |
|---|---:|---:|
| Baseline | 128.68 (4.13) | 351,846 (59,697) |
| Updated Panday Create | 139.08 (16.49) | 247,095 (39,062) |

These ten observations describe this one task and host configuration. The skill increased elapsed time by about 10 seconds per run while lowering observed token use. Currency cost is unavailable.

## Conclusion and scope limits

The metadata repair closes the specific strict-validation failure in five repeated normal-task runs, with both independent graders preferring the updated candidates on all five pairs. The dedicated `create-codex-strict-metadata` scenario was also run once as a focused regression smoke: it produced `agents/openai.yaml`, ran the full strict validator on the exact candidate, recorded exit code zero with no warnings or errors, and left the result uninstalled. This one-run check is useful regression evidence but is not a repeated estimate of failure frequency. The repair result remains narrow: it does not establish superiority over local or Anthropic `skill-creator` or Superpowers, because those treatments were not rerun on this new fingerprint and refreshed host. Natural routing, author-inaccessible holdouts, other Create tasks, and lifecycle handoffs remain unevaluated.

Raw runs and outputs are under `workspace/iteration-1/create-normal/`. Candidate validation and token/timing summaries are in `candidate-validation.json` and `comparison-summary.json`. Blind bundles, separate unblinding maps, raw grader results, and event traces are under `blind-grading/`.
