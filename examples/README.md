# Examples

Place synthetic examples here only after validating them against the pinned standards. A snippet containing placeholders is an authoring aid, not a conforming CSAF document. For Profile 9 reports, use the official OASIS examples and run the selected CSAF 2.1 validator preset before treating a document as ready.

Recommended next examples:

- A complete minimal Profile 9 report with an SSVC Selection List 2.0.0 under `metrics.content.ssvc_v2`.
- An involvement timeline showing a notification attempt, receipt confirmation, an embargo proposal and agreement, and an intended disclosure date.
- Two stakeholder evaluations of the same vulnerability with distinct sources and timestamps.
- A Vultron case snapshot mapped to a CSAF report revision, with participant and case-level states kept distinct.

The `ssvc-v2-selection-list.json` file is a focused example for the registered Supplier Cardinality decision point (`ssvc:SC:1.0.0`); its identifier is synthetic. The `involvement-fragment.json` demonstrates a report notification and an agreed embargo. Both are fragments, not a complete Profile 9 document. Validate them in the context of a complete CSAF example before using them as production fixtures.
