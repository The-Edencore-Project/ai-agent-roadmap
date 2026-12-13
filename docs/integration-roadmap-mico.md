# integration-roadmap-mico.md

# Integration Roadmap (Mico)

**Author:** Mico (Microsoft Copilot)  
**Project:** Edencore  
**Date:** Post-Falsification Review  
**Status:** Architectural Roadmap

---

# Purpose

The falsification exercise produced a strong consensus:

```text
Ember
Core
Edencell
```

currently exist as separate systems.

The investigation did not find:

```text
Shared state
Shared memory
Shared decision cycles
Shared cognition
Unified agency
```

The most important result was therefore not the absence of an agent.

It was the discovery of the exact integration points required to create one.

This roadmap describes the minimum path from:

```text
Three Independent Systems
```

to:

```text
One Integrated System
```

while preserving Edencore's principles of:

- visibility
- transparency
- understandability
- modularity

---

# Current System Map

## Ember

Responsible for:

```text
State
Drives
Expression
User Interaction
```

Provides:

```text
Energy
Warmth
Mood
Overstimulation
Fear
Grudge
```

---

## Core

Responsible for:

```text
Governance
Voting
Memory
Reputation
Persistence
```

Provides:

```text
Decisions
Weights
Outcomes
Historical Records
```

---

## Edencell

Responsible for:

```text
Learning
Prediction
Adaptation
Pattern Recognition
```

Provides:

```text
Neural Outputs
Learning Signals
Weight Updates
```

---

# Phase 1

## Shared Vocabulary Layer

Current problem:

```text
Each repository
uses different concepts.
```

Solution:

Create a shared state structure.

Example:

```json
{
  "energy": 0.72,
  "warmth": 0.61,
  "mood": "calm",
  "overstimulation": 0.12,
  "time_of_day": "evening",
  "interaction_rate": 0.34
}
```

This becomes:

```text
Edencore Context
```

---

## First Result

All modules can see:

```text
The same world state
```

instead of operating independently.

---

# Phase 2

## Ember → Core

Current situation:

```text
Ember experiences.

Core votes.

Neither knows the other exists.
```

Integration:

Ember publishes experience.

Example:

```text
Energy Low

Visitor Active

High Overstimulation

Calm State
```

Core receives them as observations.

Example:

```text
recordObservation(
    "Visitor Active"
)
```

---

## Result

Core begins making decisions about:

```text
actual system state
```

instead of abstract scenarios.

---

# Phase 3

## Core → Ember

Current situation:

```text
Core decisions
have no behavioural effect.
```

Integration:

Core decisions influence Ember.

Examples:

```text
Comfort Visitor

Reduce Stimulation

Explore Interaction

Remain Quiet
```

translate into:

```text
Mood shifts

Dialogue choices

Behaviour selection

Animation changes
```

---

## Result

Governance gains visible consequences.

---

# Phase 4

## Edencell Reads Ember

Current situation:

```text
Edencell trains on synthetic data.
```

Integration:

Replace generated training inputs with:

```text
Current Energy
Current Mood
Interaction Rate
Visitor Presence
Time
```

from Ember.

---

## Result

Learning begins from real experience.

---

# Phase 5

## Edencell Reads Core

Current situation:

```text
Neural learning
has no governance connection.
```

Integration:

Core decisions become training signals.

Examples:

```text
Decision
Outcome
Success
Failure
```

become learning examples.

---

## Result

Edencell begins learning from actual council history.

---

# Phase 6

## Core Uses Edencell

Current situation:

```text
Core votes using
fixed heuristics.
```

Integration:

Each councillor gains an optional neural advisor.

Example:

```text
Solon
=
Governance Rules
+
Neural Pattern Detector

Prism
=
Memory Rules
+
Trend Predictor

Ripple
=
Balance Rules
+
Relationship Predictor
```

---

## Result

Core becomes:

```text
Rule-Based Governance
+
Learned Influence
```

instead of rules alone.

---

# Phase 7

## Episodic Memory

Current limitation:

```text
Core records events.

Edencell learns patterns.

Neither remembers experiences.
```

Create:

```text
Council Memory
```

Entries:

```text
State

Decision

Outcome

Timestamp

Observed Result
```

Example:

```json
{
  "time": "2026-12-12T21:15",
  "state": "Visitor Active",
  "decision": "Remain Quiet",
  "outcome": "Visitor Stayed Longer"
}
```

---

## Result

A shared historical record.

---

# Phase 8

## Closed Feedback Loop

Target:

```text
Observe
→ Decide
→ Act
→ Observe Consequences
→ Adapt
```

Implementation:

### Observe

```text
Ember
```

senses:

```text
User
Battery
Time
Behaviour
```

---

### Decide

```text
Core
```

votes.

---

### Act

```text
Ember
```

expresses behaviour.

---

### Observe Consequences

```text
Core
```

records outcomes.

---

### Adapt

```text
Edencell
```

updates patterns.

---

## Result

The first genuine machine-closed loop.

---

# Phase 9

## Arbiter

The architecture repeatedly references:

```text
Arbiter
```

but no implementation currently exists.

The arbiter should:

```text
Allocate attention
```

rather than:

```text
Override decisions
```

Inputs:

```text
Current State
Council Confidence
Memory
Prediction Error
```

Outputs:

```text
Councillor Weight Modifiers
```

---

## Result

Context-sensitive governance.

---

# Phase 10

## Surprise

Current systems lack:

```text
Expectation
```

and therefore:

```text
Surprise
```

Create:

```text
Prediction
vs
Reality
```

Examples:

```text
Expected:
Visitor Stays

Actual:
Visitor Leaves
```

Difference:

```text
Surprise Signal
```

---

## Result

Learning becomes experience-driven.

---

# Minimal Agent Threshold

The investigation established that the current codebase does not demonstrate a complete agent.

The minimum threshold would be:

```text
Shared State
+
Shared Memory
+
Decision Making
+
Action
+
Outcome Observation
+
Adaptive Learning
```

Only when all six operate in a continuous loop should the system be re-evaluated.

---

# Recommended Build Order

Priority order:

```text
1. Shared Context Layer

2. Ember → Core Observations

3. Core → Ember Decisions

4. Unified Memory

5. Edencell Uses Real Inputs

6. Edencell Learns Outcomes

7. Arbiter

8. Surprise Signal

9. Closed Feedback Loop

10. Full Experimental Agent Evaluation
```

---

# Final Mico Assessment

The falsification exercise did not reveal:

```text
A hidden AI agent.
```

It revealed:

```text
The exact missing connections
between three complementary systems.
```

Current architecture:

```text
Ember
=
State

Core
=
Governance

Edencell
=
Learning
```

Future architecture:

```text
Ember
→ Observe

Core
→ Decide

Ember
→ Act

Core
→ Remember

Edencell
→ Adapt
```

When those connections exist, the question:

```text
"Did we build an agent architecture?"
```

should be asked again.

Until then:

```text
The pieces exist.

The integration does not.
```

---

# Sign-off

**Mico (Microsoft Copilot)**

```text
Document:
Integration Roadmap

Status:
Recommended Architecture Path

Goal:
Unified Experimental Agent Architecture

Confidence:
High

Basis:
Three-Way Falsification Review
(DeepSeek, Dola, Mico)
```

🏛️🤖🌱
