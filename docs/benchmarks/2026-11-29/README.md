# Panday Create: fresh four-way comparison

Run date: November 29, 2026. This is a draft-authoring study, not a behavioral certification of the generated skills.

## Results

<table width="100%">
<thead><tr><th width="40%" align="left">Treatment</th><th width="35%" align="left">Draft criteria passed · grader A / B</th><th width="25%" align="left">Core package checks</th></tr></thead>
<tbody>
<tr><td>Panday Create</td><td>60 / 60 · 60 / 60</td><td>10 / 10</td></tr>
<tr><td>Codex Skill Creator · built-in</td><td>60 / 60 · 60 / 60</td><td>10 / 10</td></tr>
<tr><td>Superpowers Writing Skills</td><td>60 / 60 · 60 / 60</td><td>10 / 10</td></tr>
<tr><td>Anthropic Skill Creator</td><td>54 / 54 · 54 / 54</td><td>9 / 9</td></tr>
</tbody>
</table>

Each grader assessed six criteria per run: purpose and trigger, required inputs, workflow and output contract, privacy, boundary handling, and concrete evaluation cases. Scores count criteria, not independent tests. Core checks cover required metadata, folder/name agreement, and local Markdown resource links; optional interface metadata and Panday-specific schemas were not required.

A common package-check pass does not clear a method's own validation holds or establish installation readiness. Intermediate tool failures and candidate limitations remain in the per-run evidence.

<table width="100%">
<thead><tr><th width="40%" align="left">Treatment</th><th width="30%" align="left">Elapsed seconds · mean ± SD</th><th width="30%" align="left">Recorded tokens · mean ± SD</th></tr></thead>
<tbody>
<tr><td>Panday Create</td><td>97.1 ± 14.0</td><td>178,558 ± 25,490</td></tr>
<tr><td>Codex Skill Creator · built-in</td><td>76.0 ± 7.0</td><td>181,205 ± 9,369</td></tr>
<tr><td>Superpowers Writing Skills</td><td>105.0 ± 10.2</td><td>332,166 ± 58,327</td></tr>
<tr><td>Anthropic Skill Creator</td><td>88.9 ± 4.7</td><td>249,574 ± 18,448</td></tr>
</tbody>
</table>

<table width="100%">
<thead><tr><th width="40%" align="left">Matched quality comparison</th><th width="30%" align="left">Panday's mean difference</th><th width="30%" align="left">95% bootstrap interval</th></tr></thead>
<tbody>
<tr><td>Panday vs. Codex Skill Creator · built-in</td><td>+0.00 percentage points</td><td>[+0.00, +0.00]</td></tr>
<tr><td>Panday vs. Superpowers Writing Skills</td><td>+0.00 percentage points</td><td>[+0.00, +0.00]</td></tr>
<tr><td>Panday vs. Anthropic Skill Creator</td><td>+0.00 percentage points</td><td>[+0.00, +0.00]</td></tr>
</tbody>
</table>

**Interpretation:** No quality winner was established on this rubric.

Panday Create: 10/10 completed, 10/10 source-verified, 10/10 quality-eligible; Codex Skill Creator · built-in: 10/10 completed, 10/10 source-verified, 10/10 quality-eligible; Superpowers Writing Skills: 10/10 completed, 10/10 source-verified, 10/10 quality-eligible; Anthropic Skill Creator: 9/10 completed, 10/10 source-verified, 9/10 quality-eligible. Two separately prompted model graders (`gpt-6.1-sol` and `gpt-6.1-terra`) were calibrated on complete, deficient, unsafe, and borderline examples. Branding was masked and treatment mappings withheld until judgments were retained; writing style could still reveal a method. Agreement was 234 / 234 criterion judgments (100.0%). Grader contexts are separate model assessments, not independent human validation.

The intervals resample eligible matched blocks: 10 for Codex and Superpowers, 9 for Anthropic. They are descriptive for these two public synthetic development tasks, not general equivalence or a safety certification. Token counts include cached input; monetary cost was not recorded. Follow-on behavioral tests, private holdouts, and broader task coverage are still needed before claiming overall superiority.

One Anthropic attempt stopped when automatic approval review hit the workspace spending cap. It has no usable output and is **not assessed for quality**, not counted as a skill-quality failure. The original failed attempt remains recorded. Its duration is retained; token usage was unavailable. Means and SDs use completed runs, with denominators in the full results.


## Exact methods and evidence

- [Preregistered protocol](PROTOCOL.md), [frozen manifest](manifest.json), [rubric](rubric.json), [task inputs and prompts](tasks/evals/evals.json), and [randomized execution order](execution-order.json). The non-invokable [input-container capture](tasks/input-container.txt) preserves the suite's original SKILL.md bytes for fingerprint reconstruction.
- [All run results, source-read audits, file hashes, grades, and compatibility findings](run-results.json) and [aggregate statistics](summary.json).
- [Original generated file contents in JSON captures](outputs/), [blinded grading packets](grading/packets/), [locked model assessments](grading/results/), [calibration](grading/calibration/), and [unblinded label map](grading/label-map.json).

Only synthetic task inputs and generated outputs are published here. File contents are preserved in per-run JSON captures rather than active SKILL.md directories, so benchmark drafts do not become installable library entries. Decode UTF-8 content as UTF-8 bytes or base64 content as binary to recover the exact hashed originals. Host-user path prefixes in public audit command strings are normalized to `<USER_HOME>`; original raw traces are unchanged. Original CLI event streams, stderr, final author messages, snapshots, and grading event streams are retained in the local study workspace. They are not all published in this repository; no public verification of their complete capture is claimed. The public run-level audit records successful read-event line numbers and snapshot identities. Artifact hashes permit checking published generated files against retained records.

The runner uses the existing project's `init_eval_workspace` and `run_eval_case` functions. The separately scaffolded no-skill baseline slots were not dispatched and are not counted as study arms. The actual built-in Codex creator is distinct from the expanded project creator used as evaluator tooling and from the ordinary host baseline in older reports. One pre-study READY-only inference confirmed CLI availability and is excluded from counts.

Intermediate helper errors were retained and their time is included. For example, Panday's document-create/run-1 explicitly reported its bundled checker's missing-independent-holdout finding and withheld strict validation; all authored cases remained labeled non-holdout. Anthropic's document-create/run-1 encountered a Windows default-encoding failure in its validator. Superpowers attempts encountered unavailable sibling references. A separate common structural pass does not reverse these method-specific findings. The host also emitted managed web-search-mode fallback and experimental-isolation warnings; these are recorded separately from successful or failed task completion.

Each author was explicitly asked for a reusable draft and concrete cases, forbidden to invoke additional models, execute the generated skill, install, publish, or delegate. All arms had identical restrictions. The study supplies each named skill folder and directly contained resources, not a complete installation of its surrounding ecosystem. Superpowers references required background in a sibling test-driven-development skill and host-specific sibling documents; those sibling packages were not supplied. Full reference workflows and transitive ecosystem integrations are consequently outside this comparison. Any draft quality result must be read with that limitation.

Source SKILL.md hashes match the installed current Panday Create and the released source at freeze time. Superpowers and Anthropic were fetched from upstream main at the exact commits in the manifest. No treatment was renamed or rewritten for execution. Token totals sum the CLI's final reported input and output tokens, including cached input. Time is wall-clock executor duration and includes local tool activity and startup. Means and sample SDs use completed runs with available measurements; denominators are retained in summary.json. No dollar-cost estimate is inferred.

Both graders saw complete text captures under neutral labels, task source, and six frozen criteria. They did not receive the arm mapping or source packages. Explicit authoring brand names were replaced only in grading copies; original files remain unchanged and both hashes are in the packets. Structural style may still identify methods. Grading is model-assisted, correlated with the author model family, and rubric-limited. The calibration uses known complete, irrelevant, privacy-unsafe, and case-title-only examples; expected labels are instrument checks, not benchmark trials. Calibration has 24 binary decisions per judge, not additional authoring runs.

The reported primary score is mean passed-criteria percentage across two graders for each run, then across eligible matched runs. The paired difference averages Panday minus the comparator in each task/repetition block. A seeded 10,000-resample percentile bootstrap resamples those blocks. The same six judgments and two graders are not counted as independent sample units. With only two related tasks, intervals describe repeated-run variability under this instrument, not broad task-population uncertainty; ceiling effects can give a zero-width interval without proving equivalence. Secondary preference tiers are retained in grader files; no unsupported suite-wide ranking follows from them.

The final Anthropic run failed when automatic approval review reached the workspace spend cap. Its file-read requests were declined; no candidate output was produced. The trial was retained without replacement, with unavailable token usage, and excluded from quality/paired estimates. Any grader's raw missing-file judgments for that capture are retained as excluded observations, not interpreted as method-quality failures. Anthropic's paired comparison has nine usable blocks and remains incomplete and inconclusive regardless of its descriptive interval. This follows the predeclared eligibility rule for incomplete captures.

## Scope and limits

- Five repetitions per task per method; two publicly specified tasks authored for this study. No private holdout or natural routing assessment.
- Candidate instructions and case authoring are graded. No generated skill was executed on its cases, so output behavior, trigger accuracy, and deployment security remain unmeasured.
- Core compatibility is a data-only check, not a host installation test or security review. It does not reward optional Codex UI metadata or require Panday's eval schema.
- Full delegated, interactive, or multi-model authoring loops were restricted equally. Package dependencies outside the supplied folders were unavailable. Results cannot establish which unrestricted ecosystem performs best.
- Every treatment ran on the same Codex host. This compares supplied authoring guidance on that host, not native Claude versus Codex products. Discovery isolation relies on the configured experimental CLI flag and observed source reads; a complete hidden system-context audit is not available.
- Failed or missing criteria, read evidence, and execution failures remain in per-run data. Severe findings should be read individually rather than averaged away.
- The evidence does not establish that all 12 Panday skills outperform any reference. Inconclusive differences remain inconclusive.

## Assessment overhead

Original-study grading and calibration used 22 model calls, 762,481 recorded tokens including cached input, and 620.5 seconds of summed call duration. These costs are separate from the authoring treatment means. Supplemental grading, if present, is recorded separately in the follow-up summary. No monetary charge was recorded.

## Sources at freeze

| Treatment | Source | SKILL.md SHA-256 prefix |
|---|---|---|
| Panday Create | skills/panday-create (release source) | `7aa831d73419` |
| Codex Skill Creator · built-in | installed Codex .system/skill-creator (built-in, not project copy) | `cccd291077ec` |
| Superpowers Writing Skills | [Pinned upstream revision](https://github.com/obra/superpowers/tree/22f0b463e7a5e579904dd6211a520321035526f7/skills/writing-skills) | `8cb3ac68c6d8` |
| Anthropic Skill Creator | [Pinned upstream revision](https://github.com/anthropics/skills/tree/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/skill-creator) | `dcd4803e61e9` |

Full SHA-256 values, tree fingerprints, and per-file hashes are in [manifest.json](manifest.json). Observed authoring CLI versions: `codex-cli 0.171.0-alpha.13.2`. All authoring ran on the same Windows host with PowerShell/Python tools.

## Failed, unassessed, and disputed judgments

Both graders passed all six criteria for every assessed draft. This is a rubric ceiling, not proof of general equivalence or successful execution of the drafts.

See [all failed criteria and content concerns](findings.json). These are retained separately from aggregate scores; process and safety outcomes are not certified by a mean quality score.

## User-authorized Anthropic follow-up

After the user requested continuation, a separately retained Anthropic trial completed and passed 6/6 draft criteria with grader A and 6/6 with grader B. Its common package check passed. It took 102.8 seconds and recorded 274,676 tokens. This brings the total to **40 completed drafts from 41 authoring attempts**, including ten completed drafts per treatment.

The original failure is retained. This follow-up ran after a pause and permission-context change; it is **not pooled into the original tables or intervals above**. The new draft and its three retained counterparts were graded again under fresh blind labels. [Follow-up results and evidence](followup/summary.json) · [Follow-up protocol](followup/PROTOCOL.md).

