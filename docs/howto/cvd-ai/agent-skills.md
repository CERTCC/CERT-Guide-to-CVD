# Agentic Skills

An agent skill is a reusable set of instructions that helps an AI agent perform a well-defined task. A skill can explain the task, its inputs and outputs, relevant standards, quality checks, and when to ask a person for a decision.<!--start-->

For CVD, well-scoped skills can make common work more consistent across Finder, Vendor, and Coordinator workflows. Skills should use shared data formats where possible and make their limits and approval requirements explicit.<!--end-->

## Skills and agents serve different purposes

An **agent** is the running system that receives tasks, accesses permitted tools, and produces results. A **skill** gives that agent task-specific instructions. The same skill may be used by different agents or in different organizations, provided each agent has the required tools and follows the organization's policy.

A skill is not a guarantee that the agent will be correct, authorized, or safe. Validate important outputs and control tool permissions independently of the skill text.

## Three cooperating CVD skills

| Skill | Purpose | Typical result |
| --- | --- | --- |
| CSAF vulnerability reporter | Turn supplied findings and updates into a structured CSAF 2.1 Profile 9 report; maintain SSVC metrics and attributable action history where applicable. | A draft report, validation findings, and a list of missing or unresolved fields. |
| SSVC evaluator | Gather evidence for configured SSVC decision points and prepare a timestamped, attributable evaluation. | An SSVC Selection List with sources and questions for reviewer attention. |
| Vultron case operator | Interpret the current coordination state and recommend a suitable next human or agent capability. | A proposed next step, responsible actor, due date or timing signal, and state update for review. |

The skills can be combined in a workflow. For example, a reporting skill can prepare a draft, an SSVC skill can assess configured decision points, and a case-operations skill can summarize the case and recommend what capability may help next. Keep outputs and approvals visible at each handoff.

## Make skills reusable

When writing or adopting a skill:

1. Name its role, supported task, and excluded tasks.
2. Identify the required inputs and the format of the output.
3. Link to authoritative schemas, policies, and tool documentation; record versions where behavior depends on them.
4. Explain how the skill handles uncertainty, conflicting evidence, missing information, and timestamps.
5. List which actions require human approval.
6. Give examples that use clearly fictional data, then review them before using them in training or production.
7. Version changes so users can tell which instructions produced a result.

Skills can be distributed in repositories and discovered by compatible agent hosts. Registries such as the [AGNTCY Open Agentic Schema Framework (OASF)](https://github.com/agntcy/oasf) can describe agents and capabilities. Treat registry records as discovery metadata, not as proof of quality, identity, authorization, or trustworthiness.

## Connect skills to tools carefully

An agent host may connect to tools through interfaces such as [MCP](https://modelcontextprotocol.io/). The [`csaf` Python package](https://pypi.org/project/csaf/) provides a CSAF MCP server started with `csaf serve mcp`; it also provides `csaf agent skill eject DIR` to write its CSAF authoring skill into a directory used by an agent host. Discover the installed server's actual tools and resources at runtime and follow the host's configuration and security guidance.

Use tool interfaces to perform bounded work such as validating a document or retrieving a case record. A connection does not itself grant authority to contact participants or disclose information. Restrict credentials, accessible data, and write permissions to what the task requires.
