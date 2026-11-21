Actors and context
==================

**Taxonomy roles involved**

| ☒ Principal — the network operator, whose authority is exercised; a human operator exercises it for each change by approving it
| ☒ Relying party — the enforcement point, which decides whether to accept the executing agent's authority before the change reaches the network elements
| ☐ Builder
| ☒ Deployer / Owner — the network operator
| ☒ Agent instance — the detection, proposing and executing agents
| ☒ User — the human operator who reviews and approves proposed changes
| ☐ Infra provider
| ☐ Attestor
| ☐ Other (specify):

**Mandates in this case** *(required)*

.. list-table::
    :header-rows: 1
    :widths: 18 16 38 28

    * - Grantor
      - Grantee
      - What is conferred
      - Governing regime
    * - Network operator
      - Detection agent
      - Read network telemetry and state within a declared domain, and raise anomalies
      - Operator's internal operations and change-management policy
    * - Network operator
      - Proposing agent
      - Propose configuration changes within a declared scope of elements and parameters, without authority to apply them
      - Operator's internal operations and change-management policy
    * - Network operator, through a human approver
      - Executing agent
      - Apply one specific approved change to named elements and parameters within a change window
      - Operator's internal operations and change-management policy

**Cross-border?**

| ☐ Yes — jurisdictions involved:
| ☒ No

**Embodied (physical actuation or sensing)?**

| ☐ Yes — physical context:
| ☒ No

**Agent action type** *(required; tick all that apply. Where several apply, the most consequential governs the case)*

| ☒ Read-only
| ☒ Consequential (reversible)
| ☐ Irreversible

The case assumes a committed change can be reversed; where it cannot, the irreversible case governs.

**Crosses organisational boundary?** *(required)*

| ☐ Yes (specify):
| ☒ No — all agents act within one operator's domain

**Risk level** *(required)*

| ☐ Low
| ☐ Medium
| ☒ High
