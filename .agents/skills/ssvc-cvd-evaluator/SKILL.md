---
name: ssvc-cvd-evaluator
description: Collect, assess, timestamp, and communicate evidence-backed SSVC decision-point selections for a vulnerability case. Use when a Finder, Vendor, Coordinator, or PSIRT needs to evaluate Technical Impact, Automatable, Supplier Cardinality, Public Safety Impact, Exploitation, or another applicable SSVC decision point; update an evaluation as evidence changes; or include an SSVC Selection List in CSAF 2.1 Profile 9.
---

# SSVC CVD Evaluator

## Objective

Create a traceable, role-aware evaluation of vulnerability properties that can be checked, updated, compared over time, and consumed by people and software. Describe what evidence supports each value; do not infer a priority outcome from a list of metrics unless the selected stakeholder decision model calls for it.

Before evaluating, consult [REFERENCES.md](REFERENCES.md) and retrieve the current SSVC object registry and decision-point definitions.

## Evaluation workflow

1. **Identify the evaluator and target.** Record whether the evaluation represents a Finder, Vendor, Coordinator, or other authorized stakeholder; identify the vulnerability and affected product scope. Do not merge assessments from different stakeholders into one unattributed result.
2. **Select a model and decision points.** Use the applicable, versioned SSVC decision model. The initial CVD set requested by this project is Technical Impact, Automatable, Supplier Cardinality, Public Safety Impact, and Exploitation. Confirm that each exact decision point exists in the current SSVC object registry and record its namespace, key, and version. Do not derive keys or value IDs from a label. If a decision point is absent or renamed, stop and report the gap; do not silently create a registered-looking value.
3. **Gather evidence for each point.** Use primary evidence where available: supplied technical report, reproducible observations, authoritative product documentation, vendor statements, exploit telemetry, and public sources. For each value, preserve source URLs or artifact IDs, observation time, evaluator, product scope, assumptions, and contradictions. Distinguish the time an event occurred from the time it was evaluated.
4. **Select values without bias.** Evaluate each decision point independently using its definition and allowed values. Keep unknown or insufficiently supported information explicit. Do not let a desired response, policy outcome, or one stakeholder's priorities alter an observed technical fact.
5. **Record timestamped evaluations.** Create an SSVC Selection List 2.0.0 with `schemaVersion`, `timestamp`, `selections`, and, where useful, `target_ids`, `references`, and `decision_point_resources`. Use RFC 3339 timestamps with a timezone. Each `Selection` must identify the exact namespace, decision-point key, version, and selected value key(s). A new evaluation is a new timestamped selection list; preserve prior artifacts rather than rewriting history.
6. **Place the result in CSAF.** For CSAF 2.1, place the Selection List under `vulnerabilities[*].metrics[*].content.ssvc_v2`. Populate the metric's `products` and `source` accurately. Keep different stakeholder evaluations or materially different timestamps in separately attributed metric objects or document revisions, following the organization's exchange policy. Set `target_ids` to the vulnerability's CVE or matching document-local ID.
7. **Validate.** Validate the Selection List against the official SSVC schema and the containing CSAF document against the CSAF 2.1 schema and applicable Profile 9 tests. Check that registered namespaces, keys, versions, values, and value ordering match the SSVC registry as of the evaluation timestamp.

## Evidence confidence

Confidence is useful context but is not a field in the SSVC Selection List 2.0.0 schema. Do not insert custom fields into `ssvc_v2`. If the organization uses confidence labels, define the scale, calibration, evidence threshold, and update rules in a separate versioned assessment contract. Keep confidence, rationale, and evidence references outside the Selection List or in an explicitly versioned CSAF extension. Mark uncalibrated confidence as qualitative; do not imply that labels are probabilities.

## CVSS handling

Keep CVSS and SSVC distinct. If CVSS is requested, retain the actual CVSS vector and version in the CSAF-native `cvss_v2`, `cvss_v3`, or `cvss_v4` field, with its source and product scope. Explain individual vector metrics when useful, but do not relabel CVSS dimensions as SSVC decision points or substitute them for an SSVC assessment. CSAF 2.1 supports both CVSS and `ssvc_v2` in the metrics content.

## Updating evaluations

- Reassess dynamic facts such as exploitation when relevant evidence changes or the configured polling interval expires.
- Keep comparatively stable facts, such as technical impact, from being re-evaluated without a reason.
- Preserve the old value, old timestamp, source, and reason for change. Record a new assessment and link it to the previous record when the implementation supports that relation.
- When the new assessment conflicts with another stakeholder's assessment, report the disagreement and evidence; do not overwrite it.
- Use `document.involvement.actions` to record that a stakeholder performed an assessment when that action belongs in the report's coordination timeline. Put the assessment values themselves in the CSAF metrics object.

## Output

Return the validated Selection List or updated CSAF metrics fragment, plus an evidence table with decision point, selected value, evaluator role, evaluation timestamp, supporting sources, confidence contract reference if present, and unresolved questions. Do not produce a combined priority label unless the caller provides the applicable decision table and asks for its result.
