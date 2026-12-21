# Connecting the dots: SSVC, Vultron, and CSAF

SSVC, Vultron, and CSAF address different parts of vulnerability response. Used together, they can help people and agents exchange structured information, understand case progress, and choose useful next steps.<!--start-->

CSAF describes vulnerability information exchanged among participants. SSVC represents evidence-based decision-point evaluations. Vultron models coordination among participants. Together they can support a repeatable workflow, provided the interfaces preserve timestamps, provenance, and human review.<!--end-->

```mermaid
flowchart TD
    People["Finder · Vendor · Coordinator"] --> Report["CSAF 2.1 Profile 9\nReport and action history"]
    Report --> Eval["SSVC\nTimestamped evaluations"]
    Eval --> Case["Vultron\nCoordination state"]
    Case --> Work["AI skills and human actions\nRecommended next steps"]
    Work --> People
```

## Give each format a clear job

### CSAF Profile 9: exchange the vulnerability report

[CSAF 2.1 Profile 9](https://docs.oasis-open.org/csaf/csaf/v2.1/csaf-v2.1.html#profile-9-vulnerability-report) is intended for exchanging vulnerability reports during CVD. It can carry affected products, vulnerability descriptions, assessments, references, and supporting information. A document can be revised as the case develops.

Where communication or coordination actions need attribution, participants can use `document.involvement.actions` to record who did what and when. Record actual actions truthfully; distinguish a plan, an attempt, and a completed action. Profile 9 makes involvement optional, so an organization should document when it expects this information in its own workflow.

### SSVC: record decision-point evaluations

[SSVC](https://certcc.github.io/SSVC/) provides a structured way to evaluate a vulnerability against decision points defined by an SSVC model. A CVD workflow might assess technical impact, automatable exploitation, supplier cardinality, public safety impact, or exploitation evidence, depending on the model in use.

CSAF 2.1 can carry SSVC v2 data in `vulnerabilities[*].metrics[*].content.ssvc_v2`. Use a conforming SSVC Selection List and preserve its timestamp and target identifiers. SSVC is an evaluation framework; it is not a complete vulnerability-report schema, and an evaluation does not replace its supporting evidence.

### Vultron: track coordination

[Vultron](https://github.com/CERTCC/Vultron) describes a protocol and model for multi-party CVD coordination. A case-management layer can use workflow state to show where a case stands, which participants are involved, and what kinds of actions may move it forward.

Vultron is an active research project; its upstream project currently says it is not ready for production use. Treat any deployment or integration as experimental unless maintainers document a production-ready release for that use. Define an adapter between CSAF reports and coordination state rather than treating the formats as interchangeable.

## Use state and measures to recommend work

An implementation can use the case state and its history to recommend a suitable capability: ask a researcher to clarify evidence, ask a vendor to check product applicability, run duplicate detection, prepare a test case, or ask a person to review a disclosure plan. Recommendations should name the information that led to them and remain subject to role and approval rules.

Operational measures can help teams find bottlenecks. Examples include dwell time in a state, time to first response, time between information updates, and the number of useful evidence updates. Metrics such as **information gain**, **information velocity**, **information productivity**, and **information spread** need local definitions before teams compare or automate against them. They are proposed operational measures, not requirements defined by CSAF, SSVC, or Vultron.

Teams may set goals such as preparing deployment before attacks are observed, but no metric or agent can guarantee that outcome. Use measures to surface delays and guide attention—not to penalize reporters or pressure participants into unsafe disclosure.

## Keep interfaces and records aligned

- Accept and return versioned, documented data structures through APIs.
- Validate CSAF documents against the selected CSAF 2.1 schema and Profile 9 checks.
- Validate SSVC evaluations against the Selection List schema and the decision model in use.
- Preserve revisions, timestamps, source attribution, and participant-specific assessments.
- Record coordination actions in the appropriate case or document history; do not infer that a message was sent from a draft alone.
- Keep external communication, embargo agreements, fix claims, and publication under authorized human or policy-controlled approval.

This separation lets each format contribute its strengths while keeping the full case understandable to people and systems.
