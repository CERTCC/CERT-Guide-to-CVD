# Interoperability contract

## CSAF 2.1 Profile 9

Use `document.category: "csaf_vulnerability_report"`. Profile 9's mandatory report content includes the product tree, vulnerability entries with a CVE or issuer-unique identifier, an adequate summary/description, and known-affected product status. Its recommended content includes vulnerability metrics; CSAF 2.1 defines `ssvc_v2` under `vulnerabilities[*].metrics[*].content` and references SSVC Selection List 2.0.0. The Profile 9 text also recommends TLP:AMBER for need-to-know coordination and permits `disclosure_date` and `document.involvement`.

The standard makes `document.involvement` optional. This project recommends recording known interactions there so the report can preserve an attributable action timeline. Every action requires acting entities, unique action ID, category, date, and status. Include receiving entities, summary, vulnerability and product references, and referenced actions where applicable. For planned public release, use the vulnerability's `disclosure_date`; for an actual embargo agreement, use an `embargo` action and the agreed disclosure date. A proposed date is not an agreement.

Profile 9 conformance does not establish semantic truth. Keep source evidence, provenance, and uncertainty explicit, and validate both the schema/profile and the case facts.

## SSVC Selection List 2.0.0

The CSAF field `ssvc_v2` uses the official SSVC Selection List schema. A Selection List identifies its schema version, timestamp, selected decision points and values, and may provide target IDs and references. Each decision point selection uses the canonical namespace, key, version, and value keys from the SSVC registry. The timestamp describes when the evaluation was made, not when the underlying event occurred.

The project-local assessment-context schema is an optional proposal for confidence and evidence metadata. It must not be inserted as unknown fields inside `ssvc_v2`. Before sharing that context in CSAF, define and validate it as a CSAF extension package or use an approved companion data contract.

## Vultron

Use Vultron's own protocol/API for case state and participant coordination. In the local system, map selected events to CSAF `involvement.actions` when those events belong in the vulnerability report's coordination timeline. Preserve both identifiers and timestamps so a consumer can distinguish a Vultron event from a CSAF report revision. Do not claim that CSAF Profile 9 replaces Vultron's protocol.

Vultron's upstream repository describes the work as a research project and says it is not ready for production use. Integrators must pin the implementation/protocol version, evaluate its current operational maturity, and protect production systems independently.

## Agent Skills and OASF

Each skill is a portable `SKILL.md` artifact under `.agents/skills/`. OASF agent records describe agents and their discoverable capabilities. OASF record `schema_version`, OASF taxonomy identifiers, skill artifact version, and repository release version are separate versioned values. Resolve skills/domains/modules from the exact OASF schema version before publishing; do not invent IDs or names.
