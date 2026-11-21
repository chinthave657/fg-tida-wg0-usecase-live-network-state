
.. raw:: latex

    \pagestyle{plain}
    \thispagestyle{plain}
    %% Suppress all TOC entries for the overview chapter (sections, subsections,
    %% Copyright addcontentsline) — restored just before \sphinxtableofcontents
    %% so chapters from Introduction onward appear in the TOC normally.
    \let\osiaorigaddcontentsline\addcontentsline
    \renewcommand{\addcontentsline}[3]{}

.. _chapter-overview:

AI agents changing live state in an operator network
====================================================

.. only:: html

    **Bounded authority, action-bound approval, pre-change checks and rollback**

.. raw:: latex

    \begin{center}\textbf{Bounded authority, action-bound approval, pre-change checks and rollback}\end{center}

Abstract
--------

This contribution proposes a WG0 use case in which AI agents change live state in an operator network: one agent detects an anomaly, a second proposes a configuration change, and a third applies it to network elements. It identifies what the enforcement point cannot check today and states seven requirements: a declared scope of authority for each agent, an operator approval bound to one specific action, validation against current network state before the change, rollback of a committed change, detection of conflicting changes between agents, an auditable record of which agent acted on whose authority, and event notification during long-running work. The same text is filed as issue 65 in the WG0 use-cases repository.

History
-------

.. list-table::
    :header-rows: 1
    :widths: 10 26 18 14 32

    * - Version
      - Document
      - Approval
      - Focus Group
      - Working Group
    * - 0.1
      - AI agents changing live state in an operator network: bounded authority, action-bound approval, pre-change checks and rollback
      - Submitted, not yet adopted
      - TIDA
      - WG0 (UCT)

Authors
-------

.. list-table::
    :header-rows: 1
    :widths: 30 40 30

    * - Name
      - Affiliation
      - Contact
    * - Venkata Ramanaiah Chintha
      - Independent
      - chinthave@gmail.com

Keywords
--------

AI agents, network operations, delegated authority, action-bound approval, pre-change validation, rollback, attribution.

.. raw:: latex

    \newpage
    \osiacenternextsection

Foreword
--------

Agentic AI systems now act as autonomous entities capable of reasoning, planning, and
executing tasks across services, infrastructures, and organizational boundaries. This
fundamentally changes the nature of identity in digital systems: identity is no longer
limited to human users and static machine instances but must also encompass autonomous,
dynamic, and goal-oriented agents. And identity alone is insufficient — the core question
extends beyond "what an entity is" to "whether, and under what conditions, that entity
should be trusted to act".

The Focus Group on Trust and Identity for humans and agentic AI (FG-TIDA) addresses trust
management and interoperable digital identity infrastructure for humans and for agentic AI,
supporting the development of secure, trustworthy digital ecosystems in which humans and
agentic AI can safely interact and collaborate.

FG-TIDA was established under Recommendation ITU-T A.7 (Focus groups: Establishment and
working procedures), with ITU-T Study Group 17 as its parent group. Further details are
available in the group's terms of reference.

For more news and updates about the TIDA Community, including its supporter organizations,
please refer to the community's published resources.

.. Intellectual Property Rights — section commented out. To restore it, remove the
   leading ".." and the indentation below, and re-add a ".. raw:: latex" block with
   "\osiacenternextsection" before the heading (to centre it on the PDF).

   Intellectual Property Rights
   ----------------------------

   ITU draws attention to the possibility that the practice or implementation of this
   Recommendation may involve the use of a claimed Intellectual Property Right. ITU takes no
   position concerning the evidence, validity or applicability of claimed Intellectual Property
   Rights, whether asserted by ITU members or others outside of the Recommendation development
   process.

   As of the date of approval of this Recommendation, ITU had not received notice of intellectual
   property, protected by patents/software copyrights, which may be required to implement this
   Recommendation. However, implementers are cautioned that this may not represent the latest
   information and are therefore strongly urged to consult the appropriate ITU-T databases
   available via the ITU-T website at http://www.itu.int/ITU-T/ipr/.
   Implementers should also be aware that the organization that originated the technically
   equivalent document listed in the Bibliography may have received notices of intellectual
   property required for the implementation of this Recommendation.

.. raw:: latex

    %% Copyright notice commented out. To restore, uncomment the lines below.
    %% \vspace{4em}
    %% \begin{center}\textcopyright{} ITU 2024\end{center}
    %%
    %% \medskip
    %% All rights reserved. No part of this publication may be reproduced, by any means whatsoever, without the
    %% prior written permission of ITU.

    %% Restore \addcontentsline so the TOC below (and Chapter 1 onward) populate.
    \let\addcontentsline\osiaorigaddcontentsline
    \sphinxtableofcontents
    \osiamainmatter

.. toctree::
    :maxdepth: 3
    :numbered:
    :hidden:

    chapters/01_identification
    chapters/02_the_situation
    chapters/03_actors_and_context
    chapters/04_theme_relevance
    chapters/05_requirements
    chapters/06_assessment_criteria
    chapters/07_duplication_check
    chapters/08_maturity
    chapters/09_ip_and_confidentiality
    chapters/10_assets
