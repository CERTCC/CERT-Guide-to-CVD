# Contributing

## Change discipline

- Keep each skill focused on a single workflow and its decision boundaries.
- Pin and cite the applicable CSAF, SSVC, Vultron, Agent Skills, and OASF versions in change descriptions.
- Preserve source attribution and distinguish normative requirements, project policy, and experimental proposals.
- Never commit real vulnerability secrets, credentials, private report URLs, or unredacted embargo material.
- Keep example data synthetic and mark fragments that are not complete schema-valid documents.

## Versioning

Use SemVer for repository and skill artifact releases. Increment a skill's `skill_version` when its instructions or output contract change. Increment the repository `VERSION` for a coordinated release. Pin the OASF schema version independently; resolve its taxonomy and modules for that exact schema version.

## Review checklist

- CSAF Profile 9 requirements are distinguished from project quality recommendations.
- `ssvc_v2` content follows Selection List 2.0.0 exactly, and decision point values are resolved from the current SSVC registry.
- Timestamp semantics distinguish event time, assessment time, action time, document revision time, and disclosure date.
- Human approval gates cover external communication, embargoes, fix status, and publication.
- Vultron participant-specific and case-shared state are not conflated.
- OASF candidates validate against the pinned official schema and use canonical taxonomy identifiers before publication.
