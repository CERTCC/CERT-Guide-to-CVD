# Customizing AI

Organizations differ in their CVD policies, products, risk models, communication channels, and approval rules. Customize agent behavior to fit those differences while keeping shared formats and safety boundaries clear.<!--start-->

Begin with the work the agent may do and the information it may use. Then configure its tools, policy instructions, and output format. Fine-tuning a model is not usually required to customize a workflow; many changes can be made with versioned skills, configuration, and tool permissions.<!--end-->

## Decide what should be organization-specific

Before connecting an agent to case data, write down:

- Which roles may use it: Finder, Vendor, Coordinator, PSIRT, or another defined role.
- Which sources it may read, including case records, product inventories, internal policies, and public references.
- Which data it may retain, log, or send to external services.
- Which outputs must follow CSAF Profile 9, an SSVC model, or a local reporting format.
- Which actions are read-only, draft-only, or permitted after approval.
- Who reviews results and resolves disputes or conflicting assessments.

Use the organization's approved CVD policy and data-handling requirements as the authority. Do not use a generic model instruction as a substitute for policy or legal review.

## Configure reusable instructions

Keep general behavior in versioned skills and put organization-specific values in reviewed configuration. This makes it easier to update policies without hiding them inside an opaque prompt. Include:

1. **Role and purpose.** For example, “prepare a coordinator-ready vulnerability report from supplied evidence.”
2. **Inputs and outputs.** Identify required fields, accepted CSAF/SSVC versions, and where uncertainty must be shown.
3. **Decision rules.** Link to the organization's chosen SSVC decision model and explain any local interpretation.
4. **Approval boundaries.** Identify actions the agent may draft and actions that require an approver.
5. **Evidence handling.** Require source attribution, timestamps, and separation of fact from inference.
6. **Escalation.** Explain what to do when information conflicts, a participant does not respond, or a deadline approaches.

Avoid embedding credentials, secrets, case-specific sensitive details, or broad authority in skill files. Use secure runtime configuration for credentials and case access.

## Connect the tools the workflow needs

Add integrations incrementally. For example, a local agent host can launch the CSAF package's MCP server using `csaf serve mcp` and discover its available tools and resources. The package can also write its authoring skill into a directory with `csaf agent skill eject DIR`. Follow the host's documentation for local model connections and MCP configuration; the exact setup depends on that host.

Limit each integration to the required operations. A validator may need access to a draft document but not permission to send it. A case-status assistant may need read access to state and timestamps but not permission to alter an embargo. Use an API adapter when systems represent the same case differently, and validate data at the boundary.

## Review before wider use

Try the customized workflow with fictional or approved test cases. Include cases with incomplete evidence, conflicting product ranges, uncertain exploitation, missed responses, changed disclosure dates, and an attempted action that did not succeed. Review whether the agent:

- Identifies missing information rather than guessing.
- Preserves source attribution and event timestamps.
- Produces valid, correctly scoped structured data.
- Separates a recommendation from an action already taken.
- Follows role-based access and human approval requirements.
- Escalates ambiguity and policy conflicts to a person.

Record the skill, model, tool, schema, and decision-model versions used in the review. Reassess after changes to any of these components.

!!! warning "AI output still needs review"

    A valid document can contain false claims, and an agent can misunderstand a case even when its tools work correctly. Keep a person responsible for assessments and disclosure decisions, and monitor the system for errors or unexpected behavior.
