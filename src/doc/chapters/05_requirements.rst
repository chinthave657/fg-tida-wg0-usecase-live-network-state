Requirements
============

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
      - An operator approval is bound to one specific proposed change, including its target elements and parameter values, so it cannot be reused for a different change.
      - Must
    * - 3
      - Technical
      - Before a change is applied, it is validated against the current state of the network, not only against the state at the time it was proposed.
      - Must
    * - 4
      - Technical
      - A participant can request reversal of a change that has already been committed, not only cancellation of work that is still pending.
      - Must
    * - 5
      - Technical
      - Agents can detect and signal that two changes target the same resource, then defer or escalate instead of applying both.
      - Must
    * - 6
      - Technical
      - Each applied change leaves an auditable record of which agent proposed it, which agent applied it, whose approval it relied on and what validation was done.
      - Must
    * - 7
      - Technical
      - Agents and the tools they use can notify each other of events during long-running work, such as continuous anomaly detection.
      - Should
