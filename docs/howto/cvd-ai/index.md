# CVD and AI

AI systems can help researchers and response teams handle vulnerability reports, gather evidence, assess risk, and coordinate work. This section describes practical ways to use those capabilities while keeping people accountable for decisions that affect disclosure, affected users, and vendors.<!--start-->

The goal is to make routine work more consistent and timely—not to remove judgment from coordinated vulnerability disclosure (CVD). Use clear data formats, recorded actions, and human review to make AI assistance understandable to everyone involved.<!--end-->

<div class="grid cards" markdown>

- :material-robot: [CVD AI Agents](./agents.md)

    ---
    {% include-markdown "./agents.md" start="<!--start-->" end="<!--end-->" %}

- :material-lightning-bolt: [Agentic Skills](./agent-skills.md)

    ---
    {% include-markdown "./agent-skills.md" start="<!--start-->" end="<!--end-->" %}

- :material-graph-outline: [Connecting the dots: SSVC, Vultron, and CSAF](./ssvc-vultron-csaf.md)

    ---
    {% include-markdown "./ssvc-vultron-csaf.md" start="<!--start-->" end="<!--end-->" %}

- :material-tune-variant: [Customizing AI](./customizing.md)

    ---
    {% include-markdown "./customizing.md" start="<!--start-->" end="<!--end-->" %}

</div>

!!! warning "Keep people responsible"

    AI output can be incomplete or wrong. A person with the right authority should review material assessments, external communications, embargo commitments, fix claims, and publication decisions.

## A practical starting point

Begin with a bounded task, such as organizing a report, checking a draft CSAF document, or preparing an evidence-backed SSVC assessment for review. Add access to case systems, external messaging, or disclosure actions only after the organization has defined and tested its approval rules.

The pages in this section describe an architecture using reusable agent skills, [SSVC](https://certcc.github.io/SSVC/), [CSAF 2.1 Profile 9](https://docs.oasis-open.org/csaf/csaf/v2.1/csaf-v2.1.html#profile-9-vulnerability-report), and [Vultron](https://github.com/CERTCC/Vultron). They distinguish existing standards and projects from proposed operational practices.
