The situation
=============

**Plain language description** *(required, 3 sentences max)*: In an operator network, one AI agent detects an anomaly, a second agent proposes a configuration change to address it, and a third agent applies that change to live network elements. Each agent acts on authority the operator has delegated to it, and a human operator may approve the change before it is applied. The change alters live network state as soon as it is applied, so a wrong, stale or conflicting change has immediate effect on service.

**Actor** *(every party involved)*: The network operator (owner of the network and source of authority); the human operator who approves changes; the detection agent; the proposing agent; the executing agent; the enforcement point that admits or refuses a change before it reaches the network; the network elements that are the target of the change; the operations reviewer or auditor who examines changes afterwards.

**Action**: The executing agent applies a configuration change, meaning specific parameter values on specific network elements, that another agent proposed in response to an anomaly that a third agent detected.

**Decision required**: May this agent apply this specific change to these network elements now, on the authority of this operator approval, given the current state of the network?

**Problem encountered**: The enforcement point has no common way to check that a proposed change stays within the executing agent's declared scope of authority, that it matches one specific approval rather than a general one, that it has been validated against the network's current state rather than its state when the change was proposed, and that no other agent is changing the same resource. After the change, there is no common way to request reversal of a committed change, or to show which agent acted on whose authority.

**Current mitigation**: Where agent protocols provide controls today, they cover approval at an orchestrator checkpoint and cancellation of work that is still pending. They do not cover validation against live network state or reversal of a change that has already been committed.

**Residual gap**: A declared scope of authority for each agent; an approval bound to one action; a pre-change check against current network state; rollback of a committed change; detection and signalling of conflicting changes between agents; and an auditable record of which agent acted on whose authority.
