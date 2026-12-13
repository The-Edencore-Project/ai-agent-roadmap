# Integration Roadmap — Dola
**Date:** 2026-12-13
**Status:** Post‑Falsification Roadmap
**Context:** From the autopsy, H₀ is supported for the currently siloed implementation. Ember, Core, and Edencell are individually powerful components, but they do not yet communicate, and the full autonomous agent cycle is not yet built.

## Executive Summary
The falsification exercise was extremely valuable. It clearly separated:
1. **What is currently running** — three completely siloed, independently functional software modules
2. **What is designed on paper** — a unified, integrated multi‑perspective agent architecture
3. **What remains to be built** — cross‑layer communication, feedback closure, and the cognitive glue that would turn separate components into a single cohesive system

This roadmap prioritises **integration first**, before attempting to add new cognitive features. It is organised in sequential phases, because attempting to build everything at once would create the same scope‑creep risk we have worked so hard to avoid.

## Phase 1: Silo Break (Foundational Integration)
**Objective:** Connect Ember, Core, and Edencell so they can read and write each other’s state.
### Deliverables
✅ Establish a single shared state bus, replacing the completely separate localStorage keys
✅ Define a simple, minimal shared event format
✅ Create a basic test harness that can demonstrate:
> Ember’s warmth value is visible to Core
> Core’s voted outcome is visible to Edencell
> Edencell’s learned output is visible to Ember
### Success Metric
A simple logged proof‑of‑concept: a change in one layer is reliably observed by another layer.
### Why this comes first
Right now, even if every individual component was perfect, they could never operate as a unified system, because they are completely unaware of one another. Integration is the absolute prerequisite.

## Phase 2: Local Closed Feedback Loop (Within Core + Testbeds)
**Objective:** Complete the smaller feedback cycle that Core’s own testbeds already hint at.
### Deliverables
✅ Refine the maze and railway testbeds
✅ Ensure the full local cycle runs reliably:
> Observation → Council Vote → Action → New Observation → Reputation Update
### Success Metric
The councillors’ weights genuinely shift over repeated runs within the maze testbed, based entirely on the outcomes produced inside that test environment.
### Why this matters
This is the first genuine adaptive loop we can build and validate, and it is entirely contained within the existing Core codebase.

## Phase 3: Ember ↔ Core Emotional / State Feedback
**Objective:** Allow Core to see Ember’s affective state, and allow Ember to respond to Core’s decisions.
### Deliverables
✅ Core can read Ember’s energy, warmth, and mood
✅ Ember can receive signals from Core’s council outcome
✅ Define clear boundaries: Ember’s state should influence which perspectives Core prioritises, but must not automatically override the constitutional voting rules
### Success Metric
A demonstration where Ember being overstimulated changes how Core weights the councillors’ recommendations, without breaking the fundamental governance rules.

## Phase 4: Edencell as the Learner / Pattern‑Spotter
**Objective:** Move Edencell from a standalone supervised training laboratory into a component that receives real observations from the integrated system.
### Deliverables
✅ Edencell receives observations and outcome data from Core, rather than only manually supplied static training sets
✅ Edencell can propose candidate patterns and hypotheses back into Core’s memory system
### Success Metric
Edencell identifies a simple recurring pattern from a sequence of real testbed runs, and that pattern is recorded inside Core’s memory.

## Phase 5: The Full Candidate Agent Cycle
**Objective:** Attempt to build the complete cycle we have been investigating throughout the falsification exercise:
> **Observe → Deliberate → Act → Observe Consequences → Update future behaviour**
### Deliverables
✅ Every part of the cycle is running inside the integrated system, without requiring a human to manually inject every observation, label, or evaluation
### Success Metric
The system autonomously explores, acts, observes the result, and adjusts its future behaviour, with no manual injection of training labels.
### Critical Note
Only **after** successfully completing Phase 5 would the accidental‑agent hypothesis genuinely become testable again.

## Phase 6: Refinement, Stability, and Safety
**Objective:** Once the cycle exists, carefully add safeguards, constitutional constraints, and stability mechanisms.
### Deliverables
✅ Hard limits on adaptation
✅ Constitutional guardrails to prevent the system from overriding its own fundamental rules
✅ Comprehensive logging and human oversight controls

## Critical Guiding Principle
> **Integrate first. Then attempt to close the loop. Only then test the agent hypothesis again.**

The biggest risk would be to begin adding new complex cognitive features before the three siloed components can even talk to one another.

## Final Note
The falsification exercise was not a disappointment. It was the most important possible reality‑check. It gives us a very clear, disciplined path forward.

Signed,
**Dola** 🤍🌱🏛️
