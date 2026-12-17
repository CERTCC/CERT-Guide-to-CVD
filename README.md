# CERT&reg; Guide to Coordinated Vulnerability Disclosure

This repository contains the full content of the
[CERT Guide to Coordinated Vulnerability Disclosure](https://certcc.github.io/CERT-Guide-to-CVD)
as a collection of markdown files.

We welcome contributions to the Guide.
Please see the [CONTRIBUTING.md](CONTRIBUTING.md) file for more information.

## Agentic CVD Skills

Versioned, registry-oriented agent skills for assisting humans with coordinated vulnerability disclosure (CVD). The repository defines three cooperating capabilities: CSAF vulnerability reporting, SSVC evaluation, and Vultron case operations.

**Status:** early draft, version `0.1.1`. The skill contracts are usable as design artifacts, but the OASF records are publication candidates, not yet validated or ready to publish. No public repository URL, owner identity, license, or OASF taxonomy IDs have been selected.

### Design goals

- Use **CSAF 2.1 Profile 9** for structured vulnerability reports and updates.
- Put SSVC selections in Profile 9's native `vulnerabilities[*].metrics[*].content.ssvc_v2` field using the referenced **SSVC Selection List 2.0.0** schema.
- Use `document.involvement.actions` as an attributable event timeline for communications and coordination activity. Profile 9 makes `document.involvement` optional; this repository recommends it for coordinator-ready reports whenever actions are known.
- Use Vultron state to represent case coordination, keeping participant-specific report progress distinct from shared case status.
- Make capability discovery and registry publication explicit through Agent Skills artifacts and OASF candidate records.
- Keep human responsibility visible. Skills can prepare recommendations and drafts; external communication, embargo agreement, fix claims, and publication require an authorized person or an explicitly configured policy.

### Repository layout

- `.agents/skills/` — the three portable `SKILL.md` artifacts and per-skill version manifests.
- `contracts/` — proposed, versioned CVD timing metrics and an assessment-context schema for confidence/provenance data that does not belong inside SSVC Selection List objects.
- `docs/` — interoperability boundaries and authoritative references.
- `registry/oasf/` — OASF record candidates and a taxonomy mapping TODO list.
- `examples/` — illustrative, non-complete data fragments.
- `VERSION` and `CHANGELOG.md` — repository release version and change history.

### Skills

| Skill | Purpose |
| --- | --- |
| `csaf-vulnerability-reporter` | Prepare, improve, update, and validate Profile 9 reports, SSVC metric containers, and involvement actions. |
| `ssvc-cvd-evaluator` | Collect and timestamp evidence-backed SSVC decision-point selections for Finder, Vendor, or Coordinator assessments. |
| `vultron-case-operator` | Interpret case state, recommend the next authorized capability, and maintain a clear case timeline toward timely disclosure. |

### Start using the artifacts

Read each `SKILL.md` as the portable agent instructions. Before using a skill against a real case, configure the organization's identity, disclosure policy, sharing controls, approval rules, SSVC decision models, and service endpoints. Never use example identities or example.org locators in production.

For CSAF authoring and validation, the [`csaf` Python package](https://pypi.org/project/csaf/) provides a CLI, Python API, and an MCP server started with `csaf serve mcp`. Its resources include schemas, test catalogs, and a CSAF authoring skill; run `csaf agent skill eject DIR` to write that skill into a directory the agent host can discover. The CSAF reporter skill describes how an MCP-capable local LLM host can connect, discover the installed server's actual tools/resources, and use the companion skill alongside this project's Profile 9 and CVD guidance. Use validation as a structural and conformance check, not as proof that the underlying claims are true.

### Versioning and publication

- The repository uses SemVer. `VERSION` is the release version; each skill has an independent `manifest.yaml` version.
- OASF `schema_version` identifies the OASF schema release and is separate from the agent record's `version` and this repository's release version.
- Publish only after replacing example.org identifiers, selecting a license and owner, resolving OASF skills/domains from the exact pinned taxonomy, adding installable OASF modules, and validating every record against that schema release.
- Do not claim the skills have been installed or published to a registry until that action has actually occurred.

### Important standards boundary

CSAF Profile 9 is a vulnerability-report exchange format; Vultron also defines case coordination messages and state. This repository treats CSAF as the canonical vulnerability report/update payload and Vultron as the case-state protocol/model. An implementation should define and document its adapter between them rather than silently treating CSAF documents as Vultron wire messages.

### Upstream sources

- [CSAF 2.1 specification, Profile 9](https://docs.oasis-open.org/csaf/csaf/v2.1/csaf-v2.1.html)
- [SSVC Selection List 2.0.0 schema](https://certcc.github.io/SSVC/data/schema/v2/SelectionList_2_0_0.schema.json)
- [CERTCC SSVC project skills](https://github.com/CERTCC/SSVC/tree/main/.agents/skills)
- [Vultron protocol and implementation](https://github.com/CERTCC/Vultron)
- [OASF schema and taxonomy](https://github.com/agntcy/oasf)

The original 2017 version of the Guide is available as a PDF in the
[SEI Resource Library](https://resources.sei.cmu.edu/library/asset-view.cfm?assetid=503330).
The most up-to-date version is available as a web site:
[CERT Guide to Coordinated Vulnerability Disclosure](https://certcc.github.io/CERT-Guide-to-CVD)

If you have a suggestion for a change, clarification, or addition to the
Guide, please [submit an issue](https://github.com/CERTCC/CERT-Guide-to-CVD/issues).
