# Skill-creation benchmark evidence · November 25, 2026

These retained studies cover one `create-normal` task: deriving a reusable skill from supplied workflow examples. They do not benchmark all twelve Panday skills, current package revisions, or natural skill selection.

## Two studies, two different Panday revisions

| Study | Panday instruction SHA-256 | Host | Result |
| :--- | :--- | :--- | :--- |
| Earlier reference comparison | `cfb3fa65bf3bc9bba4064752f5fb9847db5ae19b9af1853142ab512c1cf3c5e7` | Codex CLI `0.169.0-alpha.11.1` | Relative quality inconclusive; Panday candidates failed the study's strict package gate on missing optional UI metadata. |
| Subsequent metadata repair retest | `75237763bd06e761ecb889bbc9f43961e33a16382720e65a85457b219d17a271` | Codex CLI `0.171.0-alpha.13.2` | Panday passed the strict gate in 5/5 runs and was preferred by both graders on the same five pairs. |

Both used `gpt-6.1-sol` with low reasoning, forced activation, isolated workspaces, a shared task/fixtures within each study, and the `panday` command hidden from the task process. The current Create instructions have a different hash, recorded in [the evidence manifest](evidence-manifest.json). These results are historical observations, not verification of the current release.

## Earlier reference comparison

| Treatment | Completed / planned | Mean seconds ± sample SD | Mean recorded tokens ± sample SD |
| :--- | ---: | ---: | ---: |
| Codex host baseline | 5 / 5 | 259.15 ± 234.01 | 348,736 ± 176,020.56 |
| Panday Create · earlier revision | 5 / 5 | 112.62 ± 7.65 | 216,482 ± 22,643.42 |
| Expanded project Codex Skill Creator | 5 / 5 | 137.58 ± 14.17 | 328,661.6 ± 38,777.54 |
| Anthropic Skill Creator | 5 / 5 | 85.83 ± 3.51 | 206,740.8 ± 17,012.24 |
| Superpowers Writing Skills | 2 / 5 | 140.22 ± 3.32 | 654,181 ± 115,330.53 |

Five baseline outputs were reused for the four treatment comparisons. Thus the 17 completed comparison pairs are correlated across treatments. Three Superpowers attempts were stopped by approval/spending limits and retained as incomplete. Its timing and token statistics cover only the two completed runs, which makes them especially uncertain.

Two separately prompted model graders evaluated neutral, randomized pairs. Both passed all completed artifacts on the two broad outcome criteria. They agreed on pairwise preference in 16/17 comparisons; most preferences were ties. The rubric did not distinguish quality. It does not establish that the skills are equivalent.

The deterministic check was the local project creator's **strict Codex-target package contract**, including an evaluation manifest and optional UI metadata promoted to a strict warning failure. It is not a universal Agent Skills compatibility test or an independent safety test. Failures under this gate should not be interpreted as proof that another provider's expected package format is invalid.

[Original report](reference-comparison-report.md) · [Original summary](reference-comparison-summary.json)

## Subsequent repair retest

Five baseline and five Panday runs completed, with randomized order and matched inputs. All five Panday candidates passed the strict gate; all five baseline candidates failed it. Both graders preferred Panday in the same five pairs. Assertion agreement was 29/30 judgments. The later rubric used three criteria, so its results cannot be pooled with the earlier two-criterion grades.

Panday's mean duration was 139.08 seconds (sample SD 16.49), versus 128.68 (4.13) for baseline. Recorded tokens averaged 247,095.4 (39,062.06), versus 351,845.8 (59,696.83). Token totals include recorded cached input; they are not billable-token estimates or monetary costs. No currency cost or confidence interval was retained. Duration means were recomputed from the ten retained run records before publication; the sanitized [run metrics](retained-run-metrics.json) include the recorded token fields.

One grader's raw JSON required a formatting-only delimiter repair, retained in the original report. Both judges were model graders from the same model family, not independent human replication. The preference result is narrow and may depend on the task and rubric.

The reference skills were not rerun against this new Panday fingerprint and host. The repair retest therefore supports no head-to-head superiority claim over those references.

[Original report](metadata-repair-report.md) · [Original summary](metadata-repair-summary.json)

## Reference identity matters

- **Superpowers:** frozen `writing-skills` 7.0.1 package; source commit and tree fingerprint are in the manifest.
- **Anthropic:** frozen `skills/skill-creator` at commit `e4bb5d960d87126ff3b3a8af1a104b7db67560ba`.
- **Measured Codex creator:** the expanded project copy at `.agents/skills/skill-creator`. It has its own evaluator, validator, and lifecycle guidance.
- **Built-in Codex Skill Creator:** a different host-supplied package. It was not a dedicated controlled treatment in these studies. A Codex host baseline is not a substitute for an explicitly loaded built-in creator treatment.

## Evidence boundaries

The linked reports and machine-readable summaries are unchanged copies of retained local reports; their hashes are in [evidence-manifest.json](evidence-manifest.json). Raw transcripts, private fixture inputs, generated customer-task artifacts, and complete grader bundles are not published here. This directory is a traceable summary, not a complete independently reproducible benchmark bundle.

Natural routing, author-inaccessible holdouts, broad safety performance, and the full create-to-install lifecycle were not established by these studies. Source descriptions in the README's purpose-comparison table describe workflows, not measured ranking. No overall superiority claim follows from these results.
