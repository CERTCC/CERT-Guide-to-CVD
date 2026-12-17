# CVD AI Agents

AI agents can help people perform repeatable tasks during coordinated vulnerability disclosure (CVD). They can organize evidence, prepare structured reports, identify missing information, and suggest next steps.<!--start-->

Use an agent as an assistant operating within a defined role, approved data access, and clear human review points. An agent can prepare work; the responsible participants remain accountable for their assessments and decisions.<!--end-->

## Where agents can help

| CVD participant | Useful assistance | Decisions to keep with an authorized person |
| --- | --- | --- |
| Finder or researcher | Organize observations, compare a report with an intake checklist, draft a vulnerability description, prepare evidence references, and identify unknowns. | Confirming the finding, choosing recipients, and sending a report. |
| Vendor or supplier | Map reported products to an inventory, coordinate engineering questions, draft assessment updates, and prepare remediation status. | Confirming affected versions, approving fix claims, and agreeing to disclosure terms. |
| Coordinator or PSIRT | Summarize case history, detect unanswered requests, prepare status updates, identify possible duplicate reports, and track upcoming dates. | Setting case direction, deciding escalation, authorizing external communication, and coordinating publication. |

An agent may perform a narrow task repeatedly, such as checking that a report includes affected products, unique identifiers, evidence references, and timestamps. It should distinguish information supplied by a participant from its own inference, and mark missing or conflicting facts for review.

## A bounded agent workflow

1. **Receive a scoped task.** State the role, case identifier, allowed sources, intended audience, and expected output. Apply the case's confidentiality and handling rules.
2. **Gather and label evidence.** Record where each claim came from and when it was observed. Keep source text separate from summaries or interpretations.
3. **Prepare a structured result.** Produce a report or assessment in the format requested by the workflow, with unresolved questions clearly identified.
4. **Check the result.** Use schema and profile validators where available. A validator can check structure and defined rules; it cannot prove that a vulnerability claim is true.
5. **Request human review.** Show the evidence, assumptions, proposed next step, and any external side effect before asking an authorized person to approve it.
6. **Record what happened.** After a person acts, record the actual outcome and timestamp. Do not represent a planned or attempted action as completed.

## Set limits before adding integrations

Start with read-only or draft-producing capabilities. Expand permissions only for tasks that have a clear owner, purpose, and approval path. In particular:

- Do not let an agent send vendor messages, file a security advisory, change an embargo, deploy a patch, or publish a disclosure unless the workflow explicitly authorizes that action and captures the approval.
- Do not put secrets, credentials, or unnecessary exploit details in prompts, logs, or generated reports.
- Do not treat a model's confidence statement as evidence. Keep confidence, provenance, and the underlying evidence distinguishable.
- Do not let a missing response or a deadline automatically trigger public disclosure. Apply the organization's CVD policy and escalation process.

## Use common formats

Structured formats help participants exchange machine-readable reports and assessments. [CSAF Profile 9](https://docs.oasis-open.org/csaf/csaf/v2.1/csaf-v2.1.html#profile-9-vulnerability-report) is designed for vulnerability report exchange during CVD. [SSVC](https://certcc.github.io/SSVC/) provides a way to represent decision-point evaluations. A coordination protocol or case system can track workflow state and actions across participants.

These formats make work easier to review and pass between tools. They do not replace the participants' evidence, policy, or authority to decide what happens next.
