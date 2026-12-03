Use case proposal
=================

Identification
--------------

**Title:** AI agents changing live state in an operator network: bounded authority, action-bound approval, pre-change checks and rollback

**Submitting organization:** Independent

**Contact name:** Venkata Ramanaiah Chintha

**Contact email:** chinthave@gmail.com

**Sector** *(tick all that apply; a cross-industry case may tick more than one)*:

| ☐ Education
| ☐ Displaced persons / humanitarian
| ☐ Health
| ☐ Financial services
| ☒ Telecom
| ☐ Media and publishing
| ☐ Logistics
| ☐ Energy
| ☒ Critical infrastructure
| ☐ Smart home / IoT
| ☐ Other (specify):

The situation
-------------

**Plain language description** *(required, 3 sentences max)*: In an operator network, one AI agent detects an anomaly, a second agent proposes a configuration change to address it, and a third agent applies that change to live network elements. Each agent acts on authority the operator has delegated to it, and a human operator may approve the change before it is applied. The change alters live network state as soon as it is applied, so a wrong, stale or conflicting change has immediate effect on service.

**Actor** *(every party involved)*: The network operator (owner of the network and source of authority); the human operator who approves changes; the detection agent; the proposing agent; the executing agent; the enforcement point that admits or refuses a change before it reaches the network; the network elements that are the target of the change; the operations reviewer or auditor who examines changes afterwards.

**Action**: The executing agent applies a configuration change, meaning specific parameter values on specific network elements, that another agent proposed in response to an anomaly that a third agent detected.

**Decision required**: May this agent apply this specific change to these network elements now, on the authority of this operator approval, given the current state of the network?

**Problem encountered**: The enforcement point has no common way to check that a proposed change stays within the executing agent's declared scope of authority, that it matches one specific approval rather than a general one, that it has been validated against the network's current state rather than its state when the change was proposed, and that no other agent is changing the same resource. After the change, there is no common way to request reversal of a committed change, or to show which agent acted on whose authority.

**Current mitigation**: Where agent protocols provide controls today, they cover approval at an orchestrator checkpoint and cancellation of work that is still pending. They do not cover validation against live network state or reversal of a change that has already been committed.

**Residual gap**: A declared scope of authority for each agent; an approval bound to one action; a pre-change check against current network state; rollback of a committed change; detection and signalling of conflicting changes between agents; and an auditable record of which agent acted on whose authority.

Actors and context
------------------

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

Theme relevance
---------------

.. list-table::
    :header-rows: 1
    :widths: 22 8 10 60

    * - Theme
      - Yes
      - Primary
      - Justification (required if checked)
    * - Dynamic Identity
      - ☒
      - ☐
      - The three agents must be distinguishable from each other and from the human approver, so that a change is attributed to the agent that applied it and not only to the one that proposed it.
    * - Continuous Trust and Attestation
      - ☒
      - ☐
      - After the change, an auditable record must show which agent acted, on whose authority, and what was checked before the change was applied.
    * - Delegation
      - ☒
      - ☒
      - Authority passes from the operator, through a human approval, to the executing agent. Each agent must act only within its declared scope, and the approval must be bound to one specific action.
    * - Discovery and Cross-Border Trust
      - ☐
      - ☐
      - 
    * - Runtime Enforcement (Control Plane)
      - ☒
      - ☐
      - The decision is made at the enforcement point at the moment of applying the change: scope check, approval match, validation against current state and conflict detection.
    * - Embodied AI Identity and Trust
      - ☐
      - ☐
      - 

**Related theme proposals**:

Requirements
------------

.. list-table::
    :header-rows: 1
    :widths: 5 13 68 14

    * - #
      - Type (choose one)
      - Requirement description
      - Criticality (choose one)
    * - 1
      - Technical
      - Each agent acts only within a declared scope of authority: the network elements, parameters and change window it may touch.
      - Must
    * - 2
      - Technical
      - An operator approval is bound to one specific proposed change, including its target elements, parameter values and change window, so it cannot be reused for a different change or outside that window.
      - Must
    * - 3
      - Technical
      - Before a change is applied, it is validated against the current state of the network, not only against the state at the time it was proposed.
      - Must
    * - 4
      - Technical
      - A participant can request reversal of a change that has already been committed, not only cancellation of work that is still pending. The request, the execution of the reversal and the verification that the earlier state was restored are separate steps.
      - Must
    * - 5
      - Technical
      - Agents can detect and signal that two changes target the same resource, then defer or escalate instead of applying both.
      - Must
    * - 6
      - Technical
      - Each applied change leaves an auditable record of which agent proposed it, which agent applied it, whose approval it relied on, and each pre-change check by name with its own outcome (satisfied, violated or indeterminate). For a reversal, the record keeps the request, the execution and the verification that state was restored. The record distinguishes "no change was observed" from "no evidence that a change occurred".
      - Must
    * - 7
      - Technical
      - Agents and the tools they use can notify each other of events during long-running work, such as continuous anomaly detection.
      - Should

Assessment criteria
-------------------

**Success criteria:** The enforcement point can refuse any change that is outside the executing agent's declared scope, is not covered by a matching approval, fails validation against current network state, or collides with another agent's change. For any applied change, a reviewer can reconstruct the chain from detection, to proposal, to approval, to execution.

**Measurable metric:** The share of agent-applied changes with a complete attribution record (target: all); the number of changes applied outside a declared scope or without a matching approval (target: none); the share of committed changes for which reversal can be requested and completed.

Duplication check
-----------------

**Existing standards or SDOs** *(which existing work touches this case)*: IETF AGENTPROTO working group use cases and requirements (draft-agentic-ai-usecases-requirements-07, now being taken forward as the working group's use cases document), in particular B3-8 (authority), the B2 checkpoint (approval) and B3-10 (cancellation). 3GPP intent-driven management (TS 28.312) and the 6G study work on intents and AI in network functions.

**Overlap notes** *(why the work named above does not already solve this)*: The AGENTPROTO use cases include an operator only as a gateway for third-party agents, and none covers agents that change live network state. B3-8 limits an agent's authority but does not define scope by element, parameter and change window. The B2 checkpoint is an approval step, not validation against current network state. B3-10 covers cancellation of pending work, not reversal of a committed action. Conflict handling between agents that target the same resource is not covered. In the contributor's reading of current 3GPP work, what has been agreed decides who may send an intent and whether a network function may use AI, but not what an agent may change once an intent has been accepted; TS 28.312 addresses the management-side intent that a consumer asks of the management system. This use case is meant to complement that work by stating the identity and delegated-authority requirements at the point where an agent changes the network.

Maturity
--------

**Pilot status**

| ☒ Hypothetical
| ☐ Pilot in progress
| ☐ Deployed in production

**Reference implementation:** n/a

IP and confidentiality
----------------------

**Confidentiality level**

| ☒ Public
| ☐ FG-internal only
| ☐ Redact before publication

**IP notes** *(optional)*:

Assets
------

**Link to assets:**

| ☐ Dataset
| ☐ Code
| ☐ Protocol
| ☐ Other:

**IP notes** *(optional)*:
