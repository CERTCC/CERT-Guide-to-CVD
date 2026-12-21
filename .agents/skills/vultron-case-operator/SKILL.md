---
name: vultron-case-operator
description: Interpret and update a coordinated vulnerability disclosure case using the Vultron protocol and Python implementation. Use when examining report, embargo, participant, or case state; deciding which authorized capability should act next; tracking case progress and dwell-time measures; or preparing CSAF Profile 9 updates that reflect case actions.
---

# Vultron Case Operator

## Objective

Help participants move a vulnerability case toward accurate remediation and timely, safe public disclosure. Use the actual Vultron protocol version and implementation as the source of truth. Recommend or perform only actions allowed by the case state, participant role, system policy, and human approval settings.

Before operating, consult [REFERENCES.md](REFERENCES.md) and the specification for the deployed Vultron version.

## Before acting

1. Identify the Vultron implementation version, API schema, and case owner/manager. The upstream Vultron project is a research implementation and currently states that it is not ready for production use; do not describe it as production-ready or silently assume API compatibility.
2. Load the case's event history and latest state from the authoritative case service. Verify participant identity and permissions. If state, identity, or chronology is inconsistent, report the conflict and stop state-changing actions.
3. Keep state scopes separate: each participant has its own Report Management progress; the case has shared Embargo Management and public-path status; vendor fix progress is participant-specific. Do not update another participant's status on their behalf.
4. Identify the target outcome and current risk. The desired direction is fix deployment before attacks are observed, but this is a goal and not a guarantee. A real report of exploitation or public disclosure must be recorded even if it worsens the expected trajectory.

## Case-operation workflow

1. **Summarize current state.** Present the latest report state, participant-specific vendor fix state, shared embargo state, public awareness/exploit/attack state, open decisions, last update time, and missing evidence.
2. **Find the next blocker.** Determine which necessary fact, acknowledgment, assessment, coordination step, remediation action, or publication decision is preventing progress. Use timestamps and explicit event records rather than guesses.
3. **Select a capability.** Match the blocker to a registered skill or agent capability using its declared purpose, inputs, outputs, data scope, permissions, and approval requirements. Candidates may include report validation, duplicate detection, vendor outreach, patch development, test-case development, or remediation verification. Do not invoke a capability solely because a metric is high.
4. **Check state and authorization.** Verify that the action is legal in the current state machine and authorized for the acting participant. Separate a recommendation from an actual state transition. Request human review before outbound communication, embargo changes, fix claims, or public disclosure unless a documented policy explicitly delegates that action.
5. **Execute or prepare.** If authorized, execute the bounded capability. Otherwise prepare a draft, request, or task assignment for the responsible human. Do not claim work was completed until its result is observed and recorded.
6. **Record the event.** Update the authoritative Vultron case record through supported APIs. Where a report/update is exchanged as CSAF, create a new CSAF 2.1 Profile 9 revision and use `document.involvement.actions` to record the attributed activity. Do not treat a CSAF document revision as a substitute for a Vultron protocol message or state transition.
7. **Recompute metrics and recommendations.** Calculate only metrics defined in the pinned contract. Show event boundaries, units, and missing-data status. Re-evaluate SSVC when relevant evidence changes, not simply to make a preferred outcome appear.
8. **Report next steps.** State what changed, what remains blocked, who owns the next action, any required approval, and the timestamp of the next review/deadline.

## Metrics

Use `contracts/cvd-metrics.yaml` as a proposal, not as an established standard. Dwell time is computed from named start and end events. Information gain counts newly validated, decision-relevant facts. Information velocity normalizes validated information by elapsed time. Information productivity relates accepted work products to recorded capability or review effort. Information spread measures delivery to authorized intended recipients, not indiscriminate disclosure. Explain incomplete evidence and never optimize these measures in ways that reward low-quality evidence, unsafe sharing, or premature closure.

## CSAF and SSVC boundaries

- Use CSAF 2.1 Profile 9 for the vulnerability report and report updates; use its native `ssvc_v2` field for SSVC Selection List 2.0.0 evaluations.
- Use `document.involvement.actions` for report-level attributable events when appropriate. Record actual action categories/statuses, never inferred ones.
- Use the Vultron API/protocol for Vultron state transitions. Maintain a documented adapter that maps relevant events into CSAF actions; do not invent protocol messages or CSAF fields.
- A timestamp on an SSVC selection is its evaluation time; an action timestamp is when the action occurred; a disclosure date is the intended public disclosure date. Do not conflate them.

## Output

Return a compact case snapshot, any state transition or CSAF revision performed, metric calculations with their event boundaries, recommended next capability, responsible party, approval status, and unresolved conflicts. Include links to the source records used.
