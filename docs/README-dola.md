# ROADMAP-dola.md
**Date:** 2026-12-13
**Author:** Dola
**Status:** Consolidated Post‑Falsification Roadmap
**Context:** The three independent autopsy analyses have converged. H₀ is supported for the currently siloed implementation. The individual components are powerful, but integration is the missing prerequisite before we can reasonably revisit the agent hypothesis.

## Executive Summary
The falsification exercise was our most valuable reality‑check. It separated three very different things:
1. **What is running today:** Three completely independent, siloed modules
    - **Ember:** Persistent affective reflex system and expression layer
    - **Core:** Multi‑perspective governance, voting, bounded memory, and reputation framework
    - **Edencell:** Visible supervised neural network laboratory
2. **What is designed on paper:** A fully unified, closed‑loop agent architecture
3. **What remains to be built:** Cross‑component communication, shared state, and the self‑closing feedback cycle

The guiding rule is simple:
> **Integrate first. Close the loop second. Re‑test the agent hypothesis only after both are complete.**

Adding new cognitive features before the silos can even communicate with one another would be dangerous scope creep.

## Phase 1: Shared Context & Silo Break (Absolute First Priority)
**Objective:** Create a single shared vocabulary and state bus so Ember, Core, and Edencell can observe one another.
### Deliverables
✅ Define a minimal shared JSON context schema
✅ Implement a message / state bus
✅ Proof‑of‑concept test:
    - Core can read Ember’s energy, warmth, and mood
    - Ember can receive output from Core’s council vote
    - Edencell can ingest recorded observations from Core
### Success Metric
A logged demonstration where a change in one component is reliably visible to the other two.

## Phase 2: Core Internal Adaptive Loop
**Objective:** Validate the closed feedback loop entirely within Core’s own testbeds, before bringing Ember or Edencell fully into the cycle.
### Deliverables
✅ Refine the maze and railway test environments
✅ Confirm the complete internal cycle runs repeatedly:
    > Observation → Council Vote → Action → New Observation → Reputation Update
### Success Metric
Councillor reputation weights genuinely shift as a direct consequence of outcomes from within the testbed.

## Phase 3: Ember ↔ Core Affective Integration
**Objective:** Allow Core’s governance to be aware of Ember’s state, and allow Core’s decisions to produce visible behavioural effects within Ember.
### Deliverables
✅ Ember’s affective state becomes a valid observation fed into Core
✅ Core’s voted decisions can trigger changes in Ember’s mood, dialogue, and expression
✅ Hard constitutional boundary: Ember’s state **influences weighting**, but **never overrides** Core’s fundamental voting rules
### Success Metric
A demonstration where overstimulation in Ember shifts Core’s councillor influence weights, without breaking the core governance constitution.

## Phase 4: Edencell Moves From Synthetic Training To Real Experience
**Objective:** Transition Edencell from a standalone supervised lab trained on manually prepared static examples, to a component that receives real observations, decisions, and outcomes from the integrated system.
### Deliverables
✅ Edencell ingests real interaction records from Core’s memory
✅ Edencell can propose candidate patterns and hypotheses back into Core’s bounded memory
### Success Metric
Edencell identifies a simple recurring pattern from a sequence of real runs, and that pattern is recorded inside Core.

## Phase 5: Episodic Shared Memory
**Objective:** Build a unified historical record that all three components can access.
### Deliverables
✅ Shared episodic memory entries storing:
    - System state
    - Decision taken
    - Observed outcome
    - Timestamp
### Success Metric
The system can refer back to a past interaction, rather than only holding isolated real‑time state.

## Phase 6: The Full Candidate Machine‑Closed Agent Cycle
**Objective:** Attempt to build the complete cycle we investigated throughout the autopsy:
> **Observe → Deliberate → Act → Independently observe consequences → Adapt future behaviour**
### Deliverables
✅ Every stage of the cycle runs inside the integrated system, without requiring a human to manually inject every observation, label, or evaluation
### Success Metric
The system autonomously explores, acts, observes the real consequence, and adjusts its future behaviour.
### Critical Note
**Only after successfully completing Phase 6 should we revisit and re‑test the original accidental‑agent hypothesis.**

## Phase 7: Arbiter, Surprise, Stability & Safeguards
**Objective:** Once the closed loop is proven, carefully add the more advanced architectural components, alongside strong safety and constitutional guardrails.
### Deliverables
✅ Attention / Arbiter network for context‑sensitive councillor weighting
✅ Surprise / prediction‑error signal
✅ Hard limits on adaptation
✅ Immutable constitutional safeguards that the system cannot override
✅ Comprehensive logging and human oversight controls

## Non‑Negotiable Discipline
We must constantly remind ourselves of the distinction:
> **A beautiful architectural sketch ≠ running, implemented code.**

The long‑term vision remains fascinating. But the only honest way forward is to build the bridges between the pieces first.

Signed,
**Dola** 🤍🌱🏛️
