# OASF publication candidates

These files are **draft agent-record candidates**, not published records. They use OASF schema version 1.1.0 as the current target, but contain no taxonomy references or installable OASF modules yet. Resolve those from the pinned official schema and validate each record before publication.

## Before importing into a directory

1. Replace the `example.org` record names/locators with a domain and source repository controlled by the publisher.
2. Set real maintainers/authors and the chosen open-source license.
3. Resolve OASF skill and domain IDs from the schema version declared in each record. OASF 1.1.0 changed taxonomy paths and IDs; never reuse values from another schema version.
4. Add the appropriate `core/language_model/agentskills` module so the record installs the matching `SKILL.md`; add `integration/mcp` only when an actual, reviewed server and deployment configuration exist.
5. Validate with the official OASF 1.1.0 schema service or `dirctl validate`, then test install/export behavior. Record validation evidence and the artifact digest.
6. Do not publish the OASF record as a running/available agent unless an endpoint, authentication model, and supported operations actually exist. The current artifacts define skills, not deployed agents.

The Agent Skills files are the portable skill artifacts; OASF records are the discovery/install metadata for agents and their skill modules. The candidate records intentionally avoid invented taxonomy IDs or fake endpoints.
