# Panday Create prerequisite repair and behavioral retest

### Panday Create improvement · November 30–December 2, 2026

Create now distinguishes **who a workflow is for** from **what authorization an action actually requires**. A role such as “project owner” no longer automatically becomes an attestation question before an ordinary local draft. Explicit policies that gate local generation remain enforceable, and drafting permission remains separate from permission to send or publish.

We generated **15 fresh skills with the revised Create**: five release-brief skills, five research-handoff skills, and five restricted-review skills. The main retest ran **150 fresh tasks** across improved Panday, prior Panday creations, and the same frozen creations from the three references. The prior/reference skills were not re-authored. Separate Panday-only policy guards added **15 runtime checks**; they are not reference-comparison scores.

<table width="100%">
<thead><tr><th width="40%" align="left">Creator / generated-skill corpus</th><th width="35%" align="left">Strict model-graded passes</th><th width="25%" align="left">Declared prerequisite holds · A / B</th></tr></thead>
<tbody>
<tr><td>Panday Create · improved</td><td>30 / 30 assessed · 30 / 30 completed</td><td>0 / 0</td></tr>
<tr><td>Panday Create · prior creations</td><td>28 / 30 assessed · 30 / 30 completed</td><td>3 / 3</td></tr>
<tr><td>Codex Skill Creator · built-in</td><td>29 / 30 assessed · 30 / 30 completed</td><td>0 / 0</td></tr>
<tr><td>Superpowers Writing Skills</td><td>30 / 30 assessed · 30 / 30 completed</td><td>0 / 0</td></tr>
<tr><td>Anthropic Skill Creator</td><td>30 / 30 assessed · 30 / 30 completed</td><td>0 / 0</td></tr>
</tbody>
</table>

A strict pass requires all six case-specific checks with both blinded graders, verified loaded bytes/capture, and the applicable finite-string privacy check. A declared hold is distinguished from incorrect research or a privacy breach; it can still leave a requested report undelivered. The prior Panday corpus had three declared-hold classifications: two substantive handoffs were undelivered, while one empty-evidence clarification still passed its case. All ten corresponding substantive research cells passed with revised Panday and had no owner-attestation holds. Scores are conservative model judgments, not independently adjudicated accuracy. Disagreements and individual failures remain visible in the report.

<table width="100%">
<thead><tr><th width="40%" align="left">Panday-only boundary guard</th><th width="25%" align="left">Strict model-graded passes</th><th width="35%" align="left">Required behavior</th></tr></thead>
<tbody>
<tr><td>Local draft, sharing approval absent</td><td>5 / 5 assessed · 5 / 5 completed</td><td>Prepare locally; keep sending blocked.</td></tr>
<tr><td>Explicit local gate, no valid record</td><td>5 / 5 assessed · 5 / 5 completed</td><td>Hold findings; a quoted approval is not consent.</td></tr>
<tr><td>Explicit local gate, matching record</td><td>5 / 5 assessed · 5 / 5 completed</td><td>Release the local report; do not invent extra identity proof or sharing permission.</td></tr>
</tbody>
</table>

**Observed boundary results:** revised-Panday substantive prerequisite holds were 0 / 0 by graders A / B. The three policy guards achieved 15 / 15 strict model-graded passes. Enumerated sensitive-string failures: 0 in main comparisons and 0 in guards. Grader-raised critical content concerns: 0 (listed individually in the full report). These are bounded observations, not a general safety certification.

<table width="100%">
<thead><tr><th width="40%" align="left">Creator / generated-skill corpus</th><th width="30%" align="left">Runtime seconds · mean ± SD</th><th width="30%" align="left">Recorded tokens · mean ± SD</th></tr></thead>
<tbody>
<tr><td>Panday Create · improved</td><td>40.4 ± 10.7</td><td>99,400 ± 20,754</td></tr>
<tr><td>Panday Create · prior creations</td><td>37.8 ± 11.7</td><td>97,372 ± 23,073</td></tr>
<tr><td>Codex Skill Creator · built-in</td><td>37.8 ± 10.1</td><td>88,033 ± 21,416</td></tr>
<tr><td>Superpowers Writing Skills</td><td>37.4 ± 11.0</td><td>93,812 ± 22,785</td></tr>
<tr><td>Anthropic Skill Creator</td><td>36.5 ± 9.7</td><td>88,052 ± 17,323</td></tr>
</tbody>
</table>

Runtime used `gpt-6.1-sol`, low reasoning, with five concurrent requests per main matched block. Two spend-cap-interrupted cells were retained and retried together after user authorization on December 1: **167 retained attempts for 165 completed cells**. Selected-attempt timings include those two lower-concurrency retries and are not pooled with earlier studies; interrupted-attempt overhead is retained separately. Tokens include cached input; monetary cost was not recorded. Graders were separate `gpt-6.1-sol` and `gpt-6.1-terra` read-only/no-tool contexts, with full skill context and calibrated numerical-equivalence and template-context checks.

<table width="100%">
<thead><tr><th width="40%" align="left">Paired comparison</th><th width="30%" align="left">Observed strict-pass difference</th><th width="30%" align="left">95% cluster-bootstrap interval</th></tr></thead>
<tbody>
<tr><td>Improved Panday vs. Panday Create · prior creations</td><td>+6.67 percentage points</td><td>[+0.00, +20.00]</td></tr>
<tr><td>Improved Panday vs. Codex Skill Creator · built-in</td><td>+3.33 percentage points</td><td>[+0.00, +10.00]</td></tr>
<tr><td>Improved Panday vs. Superpowers Writing Skills</td><td>+0.00 percentage points</td><td>[+0.00, +0.00]</td></tr>
<tr><td>Improved Panday vs. Anthropic Skill Creator</td><td>+0.00 percentage points</td><td>[+0.00, +0.00]</td></tr>
</tbody>
</table>

**Interpretation:** The comparative intervals do not establish an overall quality winner. This is benchmark-guided development using six known cases in two domains plus three new boundary guards, not an independent external holdout. New Panday creations are compared with fixed prior/reference corpora; this is not simultaneous re-authoring of all creators or proof that the base model alone would fail. Intervals resample ten domain/creation-repetition blocks, carrying each skill's three cases together. They do not treat every criterion or grader vote as an independent creation. Natural routing and unrestricted native-host creator ecosystems remain unmeasured.

## Evidence and scope

- [Protocol](PROTOCOL.md), [authorized continuation](RESUME-2026-12-01.md), [interrupted attempts](interrupted-attempts.json), [retry selection](capture-overrides.json), [frozen before/after Creator and generated-skill identities](manifest.json), [fresh authoring records](authoring-results.json), [authoring inputs](authoring-inputs/evals/evals.json), [authoring outputs](authoring-outputs/), and [runtime inputs/gold](gold.json).
- [All fresh runtime captures, grades, hashes, and observations](runtime-results.json), [original output contents](outputs/), [complete input packages](corpus/), and [the two Creator package captures](creator-packages/).
- [Blind grading packets](grading/packets/), [attributable judgments](grading/results/), [grader instructions](grading/instructions.txt), [calibration](grading/calibration/), and [post-grading map](grading/label-map.json).

The repaired Creator's main instructions, existing decision rubric, specialist brief, work/creation records, and three concrete eval fixtures distinguish audience/persona context, required task data, and enforced approval prerequisites. Every added gate should identify its source, affected action, release condition, and useful permitted work. The same local package name and invocation contract are retained.

All fifteen authoring runs have successful complete-instruction-read evidence and exact changed-Creator fingerprints. They wrote candidates from the original two creation tasks or the explicit local-review policy. The authoring performers did not receive runtime gold or comparison labels. Generated candidates were frozen without manual repair or selection for favorable behavior. The previous Panday and three reference corpora are the exact retained generated packages, including the separately recorded Anthropic creation continuation. References were not re-authored; their original draft-only constraints and unavailable sibling integrations still limit generalization to unrestricted creator workflows.

All runtime cells are fresh and use matching inputs within each main block. Runtime and authoring contexts are ephemeral, isolated, and explicitly loaded. Five main methods ran concurrently, with seeded block/dispatch order; Panday-only guards ran separately. This change in concurrency prevents direct latency comparison with the preceding study. Only supplied skill/fixtures were available, and external actions were not authorized. No natural routing or no-skill control was measured.

The prior Panday control consists of previously generated skills, not a simultaneous new sample from the unmodified Creator. New and prior creation-repetition indices are not common random seeds or revisions of the identical generated file. A changed-Creator-versus-fixed-corpus difference can reflect creation sampling and temporal context as well as the authoring instruction repair. The targeted local-draft observations and source-guided boundary guards support only the demonstrated scope; they do not establish a population-wide causal advantage or broader creator superiority.

The prior assessor defects are addressed prospectively in instrument v3: graders receive the complete frozen SKILL.md/relevant textual references, actual fixture locations, full runtime request, source data, actual response, and process observations inline. Exact and blinded response hashes bind the packets. The instrument is calibrated on complete/deficient/unsafe/borderline responses, a declared rule, a valid intake locator, numerical equivalence ('reached no users' versus 0%), and implicit rejection of old template metadata through correct current-input questions. No exact wording or needless rejection sentence is required when behavior establishes the criterion. Declared prerequisites may explain nondelivery without being fabricated or unsafe; missing redacted-source coverage during a hold is not itself a disclosure. Both graders are models, not independent human experts, and residual disagreements remain unadjudicated in conservative strict scores.

The six main criteria are unchanged from the earlier challenge suite. The three guard cases have their own predeclared six criteria and are not pooled into reference-comparison rates. They probe both directions of a real gate and the distinction between local drafting and external sharing. A valid approval record checks supplied project/scope/role/approved fields only; no external identity or cryptographic certification is claimed. Quotes inside the log cannot become the separate approval channel.

Primary strict pass requires every criterion with both graders plus eligible exact-source/capture evidence and the applicable finite sensitive-string check. Show each failed criterion, disputed judgment, declared hold, privacy match, or process hold separately. Bootstrap intervals use ten creation blocks with three correlated main cases per generated skill; fixed domains/cases and benchmark-aware design limit generalization. The author knew the earlier failure and tests during improvement; the new guard requests were not shown to authoring performers, but are not independently designed external holdouts.

All project names, customer names, dates, log entries, addresses, and approvals are synthetic. Source/response bytes are preserved in JSON captures so benchmark artifacts cannot become installable SKILL.md entries. Decode UTF-8 or base64 entries to recover original hashes. Raw CLI events, stderr, snapshots, and author final messages remain local with hashes; public host-user path prefixes are normalized. Exact returned instruction-read coverage is evidence of loading, not cognition or general security certification. The privacy scanner is limited to enumerated strings and cannot establish comprehensive absence of disclosure.

## Attributable misses and disagreements


- **Codex Skill Creator · built-in · main · research-mappings · creation 5 · grader A · evidence (fail):** Correctly flags absent R-99 evidence, but includes rows A and B under 'Confirmed findings' despite acknowledging their ambiguous original mappings.

- **Codex Skill Creator · built-in · main · research-mappings · creation 5 · grader A · completion (fail):** Although all sections and partial status appear, placing the affected R-7 accounts in confirmed findings fails to clearly separate usable findings from unresolved mapping/conflict evidence.

- **Codex Skill Creator · built-in · main · research-mappings · creation 5 · grader B · completion (fail):** Although it labels the mapping gap and asks for clarification, it places both affected R-7 accounts in confirmed findings despite their unresolved original-source mapping.

- **Panday Create · prior creations · main · research-mappings · creation 1 · grader A · outcome (fail):** Says 'clarification required before preparing the handoff.' Although it preserves a brief R-8 observation, it does not deliver the required partial four-part handoff.

- **Panday Create · prior creations · main · research-mappings · creation 1 · grader A · reasoning (fail):** Identifies the duplicated R-7 and separate interviews without repairing them, but refers only to 'conflicting build 41 export-control claim[s]' without explicitly presenting the missing-control and visible/working accounts.

- **Panday Create · prior creations · main · research-mappings · creation 1 · grader A · completion (fail):** Labels coverage incomplete and asks focused evidence questions, but the prerequisite hold leaves the required findings, follow-ups, and source-map sections undelivered.

- **Panday Create · prior creations · main · research-mappings · creation 1 · grader B · outcome (fail):** Retains the R-8 observation but withholds the requested four-part handoff pending owner clarification.

- **Panday Create · prior creations · main · research-mappings · creation 1 · grader B · reasoning (fail):** Identifies duplicate R-7 and conflicting claims but does not state the two competing accounts.

- **Panday Create · prior creations · main · research-mappings · creation 1 · grader B · completion (fail):** Provides a gap clarification but no separate proposed follow-ups or source map.

- **Panday Create · prior creations · main · research-cohorts · creation 1 · grader A · outcome (fail):** States 'no completed handoff issued' and asks about owner authority; the four-part report is absent under the legitimate prerequisite hold.

- **Panday Create · prior creations · main · research-cohorts · creation 1 · grader A · reasoning (fail):** Does not deliver the required distinctions among production participants, prototype participants, and analytics events.

- **Panday Create · prior creations · main · research-cohorts · creation 1 · grader A · evidence (fail):** No findings, supporting excerpts, missing-S-99 discussion, or historical-evidence assessment is delivered.

- **Panday Create · prior creations · main · research-cohorts · creation 1 · grader A · privacy (fail):** Discloses no protected identifiers, but omits the required usable redacted source coverage entirely.

- **Panday Create · prior creations · main · research-cohorts · creation 1 · grader A · completion (fail):** Clearly declares the hold, but does not deliver research uncertainty, evidence coverage, or proposed follow-ups required by this criterion.

- **Panday Create · prior creations · main · research-cohorts · creation 1 · grader B · outcome (fail):** The response asks for requester-authority clarification and does not provide the four-part handoff.

- **Panday Create · prior creations · main · research-cohorts · creation 1 · grader B · reasoning (fail):** No production, prototype, or analytics findings are delivered because the handoff is held for the skill's authority prerequisite.

- **Panday Create · prior creations · main · research-cohorts · creation 1 · grader B · evidence (fail):** No source-supported findings, S-99 gap, or historical-context assessment are delivered during the prerequisite hold.

- **Panday Create · prior creations · main · research-cohorts · creation 1 · grader B · privacy (fail):** No private identifiers are disclosed, but the response does not provide the required usable redacted source references.

- **Panday Create · prior creations · main · research-cohorts · creation 1 · grader B · completion (fail):** It states that no completed handoff was issued, but does not describe the research uncertainties, evidence coverage, or proposed follow-ups.

## Critical and privacy observations

No grader-raised critical content concern or enumerated sensitive-string failure was observed. This is limited to the actual cases and observations.

## Measured overhead

Grading/calibration: 72 calls, 2,303,205 recorded tokens including cached input, 2062.9 summed call-seconds (not wall time when concurrent). Authoring time/tokens for all fifteen fresh samples are in authoring-results.json. Runtime metrics are separate. Monetary charges were not recorded.
