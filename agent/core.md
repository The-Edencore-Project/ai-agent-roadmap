This file is a merged representation of the entire codebase, combined into a single document by Repomix.
The content has been processed where security check has been disabled.

# File Summary

## Purpose
This file contains a packed representation of the entire repository's contents.
It is designed to be easily consumable by AI systems for analysis, code review,
or other automated processes.

## File Format
The content is organized as follows:
1. This summary section
2. Repository information
3. Directory structure
4. Repository files (if enabled)
5. Multiple file entries, each consisting of:
  a. A header with the file path (## File: path/to/file)
  b. The full contents of the file in a code block

## Usage Guidelines
- This file should be treated as read-only. Any changes should be made to the
  original repository files, not this packed version.
- When processing this file, use the file path to distinguish
  between different files in the repository.
- Be aware that this file may contain sensitive information. Handle it with
  the same level of security as you would the original repository.

## Notes
- Some files may have been excluded based on .gitignore rules and Repomix's configuration
- Binary files are not included in this packed representation. Please refer to the Repository Structure section for a complete list of file paths, including binary files
- Files matching patterns in .gitignore are excluded
- Files matching default ignore patterns are excluded
- Security check has been disabled - content may contain sensitive information
- Files are sorted by Git change count (files with more changes are at the bottom)

# Directory Structure
````
.github/
  workflows/
    build-apk.yml
core/
  council.js
  memory.js
  README.md
  reputation.js
  storage.js
  voting.js
docs/
  architecture.md
  council_design.md
  cybersecurity.md
  market_demand_strategy.md
  mico_test_list.md
  monetization.md
tests/
  city/
    css/
      styles.css
    index.html
  energy/
    css/
      styles.css
    index.html
  healthcare/
    css/
      styles.css
    index.html
  maze/
    css/
      styles.css
    index.html
  railway/
    css/
      styles.css
    docs/
      definition.md
      railway‑scenarios.md
    src/
      evaluation.js
      ui.js
    capacitor.config.js
    index.html
    package.json
CHANGELOG.md
README.md
ROADMAP.md
````

# Files

## File: .github/workflows/build-apk.yml
````yaml
name: Build Railway APK

on:
  push:
    branches:
      - main
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: tests/railway

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Install dependencies
        run: npm install

      - name: Build Railway
        run: npm run build

      - name: Ensure Android platform exists
        run: |
          if [ ! -d "android" ]; then
            npx cap add android
          fi

      - name: Sync Capacitor
        run: npx cap sync android

      - name: Build Debug APK
        run: |
          cd android
          chmod +x gradlew
          ./gradlew assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: edencell-railway-debug-apk
          path: tests/railway/android/app/build/outputs/apk/debug/app-debug.apk
````

## File: core/council.js
````javascript
/**
 * Edencell — Core Council v1.0
 *
 * CANONICAL IMMUTABLE COUNCILLOR IDENTITIES
 *
 * Identity (frozen, permanent):
 *   id, key, name, emoji, role
 *
 * Runtime State (created dynamically for every council instance):
 *   weight, vote, reasoning, memory, performance
 *
 * Domain‑agnostic. Reused across:
 * maze, railway, energy, healthcare, cybersecurity, ecology, city planning...
 *
 * Domain‑specific interpretation of each councillor's role lives inside each individual testbed,
 * NOT inside this shared core file.
 */

export const COUNCIL_VERSION = '1.0.0';

export const DEFAULT_COUNCIL = Object.freeze([
    Object.freeze({
        id: 0,
        key: 'solon',
        name: 'Solon',
        emoji: '🐚',
        role: 'Possibilities'
    }),
    Object.freeze({
        id: 1,
        key: 'lumen',
        name: 'Lumen',
        emoji: '✨',
        role: 'Exploration'
    }),
    Object.freeze({
        id: 2,
        key: 'vertex',
        name: 'Vertex',
        emoji: '🌿',
        role: 'Direction'
    }),
    Object.freeze({
        id: 3,
        key: 'prism',
        name: 'Prism',
        emoji: '💎',
        role: 'Memory'
    }),
    Object.freeze({
        id: 4,
        key: 'ripple',
        name: 'Ripple',
        emoji: '🌊',
        role: 'Balance'
    })
]);

/**
 * Find a single councillor by their stable string key
 * @param {Array} council
 * @param {string} key
 * @returns {Object|undefined}
 */
export function findCouncillor(council, key) {
    return council.find(c => c.key === key);
}

/**
 * Find a single councillor by numeric id
 * @param {Array} council
 * @param {number} id
 * @returns {Object|undefined}
 */
export function findCouncillorById(council, id) {
    return council.find(c => c.id === id);
}

/**
 * Find a single councillor by name
 * @param {Array} council
 * @param {string} name
 * @returns {Object|undefined}
 */
export function findCouncillorByName(council, name) {
    return council.find(c => c.name === name);
}

/**
 * Create a brand new live council instance
 * All runtime state is initialised fresh.
 * Accepts granular per‑councillor overrides.
 * @param {Object} councillorOverrides
 * @returns {Array}
 */
export function createCouncil(councillorOverrides = {}) {
    return DEFAULT_COUNCIL.map(c => ({
        ...c,
        weight: 1.0,
        vote: null,
        reasoning: '',
        memory: {
            observations: [],
            decisions: [],
            outcomes: [],
            patterns: [],
            hypotheses: []
        },
        performance: {
            supported: 0,
            total: 0
        },
        ...(councillorOverrides[c.key] || {})
    }));
}

/**
 * FULL factory reset — creates a completely brand‑new clean council
 * This guarantees absolutely no leftover custom properties.
 * @param {Object} councillorOverrides
 * @returns {Array}
 */
export function resetCouncilState(councillorOverrides = {}) {
    return createCouncil(councillorOverrides);
}

/**
 * ROUND reset — ONLY clears temporary per‑simulation‑round state
 * Preserves long‑term performance, reputation and permanent memory
 * @param {Array} council
 * @returns {Array}
 */
export function resetRoundState(council) {
    return council.map(c => ({
        ...c,
        vote: null,
        reasoning: ''
    }));
}
````

## File: core/memory.js
````javascript
/**
 * Edencell — Core Memory v1.0
 *
 * MEMORY RECORDING ONLY.
 *
 * Pattern recognition, summarisation, and intelligence belong in separate later modules.
 *
 * Functions:
 *  recordMemory() — generic recorder for all memory categories
 */

export const MEMORY_LIMITS = Object.freeze({
    MAX_RECORDS: 100
});

export const MEMORY_CATEGORIES = Object.freeze({
    OBSERVATIONS: 'observations',
    DECISIONS: 'decisions',
    OUTCOMES: 'outcomes',
    PATTERNS: 'patterns',
    HYPOTHESES: 'hypotheses'
});

/**
 * Generic memory recording function
 * Accepts an optional injectable timestamp for deterministic testing, replay, and historical imports
 * @param {Array} council
 * @param {string} councillorKey
 * @param {string} category
 * @param {Object} item
 * @param {number} [timestamp = Date.now()]
 * @returns {Array} updated council
 */
export function recordMemory(council, councillorKey, category, item, timestamp = Date.now()) {
    if (!Object.values(MEMORY_CATEGORIES).includes(category)) {
        throw new Error(`Unknown memory category: ${category}`);
    }

    return council.map(councillor => {
        if (councillor.key !== councillorKey) return councillor;

        const memory = councillor.memory || {};
        const existing = memory[category] || [];

        const record = {
            timestamp,
            ...item
        };

        const updated = [...existing, record].slice(-MEMORY_LIMITS.MAX_RECORDS);

        return {
            ...councillor,
            memory: {
                ...memory,
                [category]: updated
            }
        };
    });
}
````

## File: core/README.md
````markdown
# Edencell Core

**Version:** 1.0.0  
**Status:** Stable Foundation

---

## What Is Edencell Core?

Edencell Core is the constitutional governance framework that powers every Edencell testbed.

It is not a game.

It is not a railway simulator.

It is not an energy planner.

It is not a cybersecurity tool.

Instead, it defines the universal rules by which a council of perspectives can observe, vote, learn, remember, and evolve.

Different environments can be attached to the Core, but the Core itself remains domain‑agnostic.

---

## Philosophy

Edencell is built around a simple idea:

> Good decisions emerge from multiple perspectives, transparent reasoning, memory, and learning over time.

The Core provides the rules that make this possible.

---

## The Five Councillors

The same councillors exist across every testbed.

| Councillor | Role |
|------------|------|
| 🐚 Solon | Possibilities |
| ✨ Lumen | Exploration |
| 🌿 Vertex | Direction |
| 💎 Prism | Memory |
| 🌊 Ripple | Balance |

These identities never change.

Only their domain-specific interpretation changes.

Example:

### Railway

- Solon → Possible routes
- Lumen → Explore underserved areas
- Vertex → Improve network value
- Prism → Learn from previous projects
- Ripple → Balance competing priorities

### Cybersecurity

- Solon → Available response options
- Lumen → Investigate unusual threats
- Vertex → Fast containment
- Prism → Pattern recognition
- Ripple → Balanced response

---

# Architecture

```txt
Council
    ↓
Voting
    ↓
Outcome Evaluation
    ↓
Reputation
    ↓
Memory
    ↓
Storage
```

The Core provides the framework.

Individual testbeds provide the problem space.

---

# Core Modules

## council.js

Defines the immutable councillor identities.

Responsibilities:

- Create new councils
- Find councillors
- Reset council state
- Maintain councillor definitions

The council module does not vote.

The council module does not learn.

It only defines who participates.

---

## voting.js

Handles voting mechanics.

Responsibilities:

- Tally weighted votes
- Resolve ties
- Determine outcomes
- Handle abstentions

Critical rule:

> Voting determines a winner.
> Voting does not determine success.

The voting engine never decides whether an outcome was good.

That evaluation belongs to the testbed.

---

## reputation.js

Handles influence and learning.

Responsibilities:

- Track performance
- Update influence weights
- Apply reputation strategies

Critical rule:

> Reputation is earned through successful outcomes, not through majority agreement.

A councillor gains influence because its recommendations helped produce good results.

A councillor does not gain influence merely by supporting the winning vote.

---

## memory.js

Records events.

Responsibilities:

- Store observations
- Store decisions
- Store outcomes
- Maintain bounded memory histories

Critical rule:

> Memory records facts.
> Memory does not interpret facts.

Pattern recognition belongs in future intelligence layers.

---

## storage.js

Persists state.

Responsibilities:

- Save council state
- Load council state
- Clear saved state

Storage contains no decision logic.

Storage simply stores and retrieves data.

---

# Design Principles

## Domain Agnostic

The Core should work unchanged across:

- Maze Navigation
- Railway Planning
- Energy Systems
- Cybersecurity
- Healthcare
- Ecology
- City Planning
- Future testbeds

---

## Transparent Decisions

Every decision should be inspectable.

The system should explain:

- Who voted
- Why they voted
- What happened
- How influence changed

---

## Learning Through Outcomes

The council learns from evaluated outcomes.

The council does not learn from popularity.

---

## Bounded Complexity

The Core should remain:

- Lightweight
- Readable
- Modular
- Testable

Complex reasoning belongs in higher layers.

---

# Current Status

## Core v1.0

Completed:

- ✅ Council
- ✅ Voting
- ✅ Reputation
- ✅ Memory
- ✅ Storage

Next:

- 🚆 Railway Testbed
- ⚡ Energy Testbed
- 🛡️ Cybersecurity Testbed
- 🏥 Healthcare Testbed

---

# Long-Term Vision

Edencell Core is intended to become a reusable governance framework.

The same constitutional structure should be capable of operating across many different decision environments while preserving:

- Multiple perspectives
- Transparent reasoning
- Memory
- Reputation
- Adaptation over time

The Core defines how decisions happen.

The testbeds define what decisions are being made.
````

## File: core/reputation.js
````javascript
/**
 * Edencell — Core Reputation v1.0
 *
 * THIS IS WHERE THE LEARNING HAPPENS.
 *
 * GOLDEN NON‑NEGOTIABLE RULE:
 * Reputation / weight MUST be updated from the TESTBED‑PROVIDED OUTCOME EVALUATION.
 * Reputation MUST NEVER be updated merely because a councillor voted for the winning vote option.
 *
 * The vote winner is NOT the same thing as the successful real‑world outcome.
 *
 * FUTURE ROADMAP:
 * v1.0: supported / total
 * v1.1: supported, neutral, harmful
 * v2.0: rolling‑window performance decay
 *
 * Input:
 *   - council
 *   - evaluation (supplied by the testbed — this tells us which councillors' recommendations contributed to success)
 *   - strategy (optional pluggable weight‑calculation strategy)
 *
 * Output:
 *   - updated councillor performance statistics
 *   - recalculated influence weights
 */

export const REPUTATION_LIMITS = Object.freeze({
    MIN_WEIGHT: 0.5,
    MAX_WEIGHT: 1.5,
    CONFIDENCE_THRESHOLD: 20
});

/**
 * Update councillor performance statistics
 * @param {Array} council
 * @param {Object} evaluation
 * @param {Array<string>} [evaluation.supportedKeys] — keys of councillors whose recommendation contributed to a successful outcome
 * @returns {Array} new updated council
 */
export function updatePerformance(council, evaluation) {
    const supportedKeys = evaluation?.supportedKeys || [];

    return council.map(councillor => {
        const wasSupported = supportedKeys.includes(councillor.key);

        return {
            ...councillor,
            performance: {
                ...councillor.performance,
                supported: councillor.performance.supported + (wasSupported ? 1 : 0),
                total: councillor.performance.total + 1
            }
        };
    });
}

/**
 * Default linear weight‑calculation strategy with confidence scaling
 * Reputation must be earned over time — a single lucky success does NOT immediately max out influence!
 * @param {number} supported
 * @param {number} total
 * @returns {number} calculated weight
 */
export function defaultWeightStrategy(supported, total) {
    if (total === 0) return 1.0;

    const accuracy = supported / total;
    const confidence = Math.min(total / REPUTATION_LIMITS.CONFIDENCE_THRESHOLD, 1);
    const adjustedAccuracy = 0.5 + ((accuracy - 0.5) * confidence);
    const rawWeight = 1.0 + (adjustedAccuracy - 0.5);

    return Math.max(REPUTATION_LIMITS.MIN_WEIGHT, Math.min(REPUTATION_LIMITS.MAX_WEIGHT, rawWeight));
}

/**
 * Recalculate influence weight using the provided (or default) strategy
 * @param {Array} council
 * @param {Function} [strategy]
 * @returns {Array} council with recalculated weights
 */
export function recalculateWeights(council, strategy = defaultWeightStrategy) {
    return council.map(councillor => {
        const { supported, total } = councillor.performance;

        return {
            ...councillor,
            weight: strategy(supported, total)
        };
    });
}

/**
 * Full reputation update pipeline
 * @param {Array} council
 * @param {Object} evaluation
 * @param {Function} [strategy]
 * @returns {Array} fully updated council
 */
export function updateReputation(council, evaluation, strategy) {
    const withNewPerformance = updatePerformance(council, evaluation);
    const withNewWeights = recalculateWeights(withNewPerformance, strategy);
    return withNewWeights;
}
````

## File: core/storage.js
````javascript
/**
 * Edencell — Core Storage v1.0
 *
 * STORAGE ONLY PERSISTS AND RETRIEVES STATE.
 *
 * NO business logic, no voting, no reputation, no memory analysis belongs here.
 */

import { COUNCIL_VERSION } from './council.js';

export const STORAGE_KEY = 'edencell_council_v1.0';

/**
 * Save the full council state with version metadata
 * @param {Array} council
 */
export function saveState(council) {
    const payload = {
        version: COUNCIL_VERSION,
        council
    };
    localStorage.setItem(STORAGE_KEY, JSON.stringify(payload));
}

/**
 * Load the complete saved payload (including version) with corruption protection
 * @returns {Object|null}
 */
export function loadState() {
    try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return null;

        return JSON.parse(raw);
    } catch {
        return null;
    }
}

/**
 * Check whether saved state currently exists
 * @returns {boolean}
 */
export function stateExists() {
    return localStorage.getItem(STORAGE_KEY) !== null;
}

/**
 * Clear all saved council state
 */
export function clearState() {
    localStorage.removeItem(STORAGE_KEY);
}
````

## File: core/voting.js
````javascript
/**
 * Edencell — Core Voting v1.0
 *
 * This module owns ONLY the mechanics of casting, tallying, and resolving votes.
 *
 * CRITICAL RULE:
 * Voting determines a winner.
 * Voting does NOT determine success.
 * Success evaluation belongs to the testbed and/or reputation engine.
 *
 * Core voting is intentionally domain‑blind.
 * Options are opaque identifiers.
 * The voting engine does not know what an option represents.
 *
 * null = abstain
 */

/**
 * Tally all weighted votes and build councillor breakdown
 * @param {Array} council
 * @returns {Object} vote totals + councillor breakdown
 */
export function tallyVotes(council) {
    const totals = {};
    const breakdown = {};

    council.forEach(councillor => {
        if (councillor.vote === null) return; // Abstention

        if (!totals[councillor.vote]) totals[councillor.vote] = 0;
        totals[councillor.vote] += councillor.weight;

        if (!breakdown[councillor.vote]) breakdown[councillor.vote] = [];
        breakdown[councillor.vote].push(councillor.key);
    });

    return { totals, breakdown };
}

/**
 * Resolve a tied vote
 * Accepts an optional custom tie‑breaker function, and an injectable random function for deterministic replay
 * @param {Array<string>} tiedOptions
 * @param {Function} [tieBreaker]
 * @param {Function} [randomFn = Math.random]
 * @returns {string} winning option key
 */
export function resolveTie(tiedOptions, tieBreaker, randomFn = Math.random) {
    if (tiedOptions.length === 1) return tiedOptions[0];

    if (tieBreaker) {
        const tieResult = tieBreaker(tiedOptions);
        if (tiedOptions.includes(tieResult)) return tieResult;
    }

    // Unbiased random fallback — avoids favouring the first listed option
    return tiedOptions[Math.floor(randomFn() * tiedOptions.length)];
}

/**
 * Determine the final outcome
 * @param {Array} council
 * @param {Object} [options]
 * @param {Function} [options.tieBreaker]
 * @param {Function} [options.randomFn]
 * @returns {Object} outcome
 */
export function determineOutcome(council, options = {}) {
    const { totals, breakdown } = tallyVotes(council);
    const participantCount = council.filter(c => c.vote !== null).length;
    const abstentions = council.filter(c => c.vote === null).map(c => c.key);

    if (Object.keys(totals).length === 0) {
        return Object.freeze({
            completed: false,
            winner: null,
            totals: {},
            breakdown: {},
            isTie: false,
            winningWeight: 0,
            participantCount,
            abstentions,
            message: 'No votes were cast — all councillors abstained'
        });
    }

    const sorted = Object.entries(totals).sort((a, b) => b[1] - a[1]);
    const topScore = sorted[0][1];
    const tiedOptions = sorted.filter(entry => entry[1] === topScore).map(entry => entry[0]);
    const isTie = tiedOptions.length > 1;

    const winner = isTie ? resolveTie(tiedOptions, options.tieBreaker, options.randomFn) : sorted[0][0];

    return Object.freeze({
        completed: true,
        winner,
        totals,
        breakdown,
        isTie,
        winningWeight: topScore,
        participantCount,
        abstentions
    });
}
````

## File: docs/architecture.md
````markdown
Placeholder
````

## File: docs/council_design.md
````markdown
Placeholder
````

## File: docs/cybersecurity.md
````markdown
Cybersecurity is actually one of the **best candidates** for an Edencell-style council.

The reason is simple:

```txt
Cybersecurity is full of trade-offs.
```

There is rarely one "correct" answer.

### Example

A threat is detected.

Different councillors might argue:

```txt
🛡️ Sentinel
Prioritise security.

💰 Ledger
Minimise business disruption.

⚡ Pulse
Maintain system availability.

👤 Citizen
Protect user privacy.

📜 Atlas
Ensure regulatory compliance.
```

The council votes:

```txt
Shut down service?
Monitor?
Block?
Quarantine?
Investigate?
Ignore?
```

That's a genuine governance problem.

---

### Cybersecurity Test Ideas

#### 1. SOC (Security Operations Centre)

User acts as incident manager.

Events occur:

```txt
Suspicious login
Malware alert
Data access anomaly
Phishing email
```

The council debates response actions.

Very realistic.

---

#### 2. Ransomware Response

Councillors evaluate:

```txt
Recover backup
Pay ransom
Isolate systems
Notify authorities
```

Excellent for training.

---

#### 3. Network Defence Simulator

Protect:

```txt
Servers
Users
Databases
Email systems
Cloud services
```

while managing finite resources.

---

#### 4. Cyber Budget Council

Spend limited funds on:

```txt
Training
Firewalls
Monitoring
Backups
Pen testing
Staff
```

An extremely real-world problem.

---

#### 5. Smart Home Cyber Council

Very close to Edencore.

Council manages:

```txt
Home hub
Solar
Battery
Cameras
IoT devices
Wi-Fi
```

while balancing:

```txt
Security
Privacy
Convenience
Cost
```

That feels especially aligned with your long-term vision.

---

### Commercial Potential

Of all your ideas so far:

```txt
Maze               Medium-Low
Railway            Medium
Energy             High
Smart Home         Very High
Cybersecurity      Very High
```

Why?

Because organisations already pay for:

- cyber awareness training
- incident-response exercises
- governance simulations
- risk assessment tools

So a council-based cyber simulator is solving a recognised problem.

---

### The Most Interesting Version

Not:

```txt
Can the AI find hackers?
```

Many products already do that.

Instead:

```txt
Can multiple AI perspectives help humans
make better security decisions?
```

That's far more novel and much closer to the Edencell philosophy.

A future test structure might look like:

```txt
tests/
├── maze/
├── railway/
├── energy/
├── city/
├── healthcare/
├── smart-home/
├── cyber-budget/
├── soc-simulator/
└── ransomware-response/
```

Of all the future tests you've mentioned, **Smart Home Council**, **Energy Grid**, and **Cybersecurity Council** are the three I'd bet on having the strongest real-world potential.
````

## File: docs/market_demand_strategy.md
````markdown
I actually think your scepticism is justified.

If we're talking about **market size**, **urgency**, and **willingness to pay**, then cybersecurity is arguably much bigger than smart homes.

I'd roughly think of it like this:

### Market Demand

```txt
Cybersecurity      ⭐⭐⭐⭐⭐
Healthcare         ⭐⭐⭐⭐⭐
Energy             ⭐⭐⭐⭐
Infrastructure     ⭐⭐⭐⭐
Budgeting          ⭐⭐⭐
Smart Home         ⭐⭐
Maze               ⭐
```

The reason is simple:

### Cybersecurity has pain

Organisations already spend huge amounts on:

- Security Operations Centres (SOC)
- Risk assessment
- Incident response
- Compliance
- Threat modelling
- Security awareness

A cybersecurity council doesn't have to create a new market.

It enters an existing one.

---

### Smart homes have a different problem

People buy:

- convenience
- comfort
- automation

Most people don't wake up thinking:

> I need a governance council for my house.

That's a much harder sale.

---

### Where cybersecurity gets interesting for Edencell

Most security products are trying to answer:

```txt
What is the threat?
```

An Edencell Council could instead focus on:

```txt
What should we do?
```

That's a different problem.

For example:

```txt
Incident detected

🐚 Solon
Available response options?

✨ Lumen
Could this be a novel attack?

🌿 Vertex
Fastest route to containment?

💎 Prism
Have we seen this pattern before?

🌊 Ripple
Best overall balance?
```

That's much closer to decision governance than threat detection.

---

### If I were ranking business opportunity

For the next decade I'd probably say:

```txt
1. Cybersecurity
2. Healthcare
3. Energy
4. Public Policy / Governance
5. Infrastructure
6. Smart Home
7. Railway
8. Maze
```

---

### The really big opportunity

I wouldn't position Edencell as:

```txt
A cybersecurity app.
```

I'd position it as:

```txt
A multi-perspective decision engine.
```

Then prove it in:

- Cybersecurity
- Healthcare
- Energy
- Infrastructure

If the same council architecture performs well across all four, that's much more valuable than a single cyber product because you've demonstrated a general governance framework rather than another point solution.

So on this point, Dan, I think your instinct is reasonable. If I were looking purely at commercial potential, I'd probably put **Cybersecurity Council** above **Smart Home Council**. The bigger question becomes whether you want the first successful test to target the largest market, or the market most closely aligned with the long-term Edencore vision. Those aren't necessarily the same thing.
````

## File: docs/mico_test_list.md
````markdown
Mico's advice: don't just build tests, build **domains of governance**. The strongest Edencell proof is showing the same council architecture working across very different decision spaces.

### Tier 1: Core Demonstrators
1. 🌀 Maze Navigation
2. 🚆 Railway Planning
3. ⚡ Energy Grid
4. 🌆 City Development
5. 🏥 Healthcare Allocation
6. 🌳 Ecology Management
7. 🚰 Water Network
8. 🗑️ Waste Management
9. 🏫 Education Planning
10. 🚓 Emergency Response

### Tier 2: Resource Allocation
11. 💰 Budget Council
12. 🍽️ Food Distribution
13. 🏠 Housing Development
14. 🔋 Battery Storage Strategy
15. 🚗 Transport Investment
16. 🌐 Internet Infrastructure
17. ⛴️ Port Expansion
18. ✈️ Airport Planning
19. 🛒 Supply Chain Routing
20. 📦 Logistics Network

### Tier 3: Multi-Goal Governance
21. 👑 Kingdom Simulator
22. 🏝️ Island Colony
23. 🚀 Mars Settlement
24. 🌍 Climate Policy
25. 🏭 Industrial Region
26. 🌾 Agricultural Planner
27. 🐟 Fisheries Management
28. 🌲 Forest Stewardship
29. ⚖️ Public Policy Council
30. 🏛️ National Infrastructure Board

### Tier 4: Very Edencell-Specific
31. 🏡 Smart Home Council
32. ☀️ Home Solar Council
33. 🔌 Energy Independence Planner
34. 🤖 AI Governance Council
35. 🧠 Memory Management Council
36. 📡 Planetary Sensor Network
37. 🌊 Coastal Defence Planner
38. 🚢 Project Sealion Simulator
39. 🌱 Garden City (Paradisio) Planner
40. 🏛️ Edencore Grand Council

### My Top 10 For Edencell

If I were building the roadmap:

```txt
1. Maze
2. Railway
3. Energy Grid
4. City Development
5. Budget Council
6. Healthcare Allocation
7. Climate Policy
8. Smart Home Council
9. AI Governance Council
10. Paradisio Garden City Planner
```

This sequence progressively demonstrates:

```txt
Navigation
↓
Infrastructure
↓
Resources
↓
Cities
↓
Finance
↓
Public Services
↓
Civilisation Scale
↓
Edencore Scale
```

The ones I'd personally prioritise after Railway are **⚡ Energy Grid**, **💰 Budget Council**, and **🏡 Smart Home Council**, because they connect most directly to your Edencore, solar-stack, and home-intelligence vision.
````

## File: docs/monetization.md
````markdown
# Q: Could these tests... When built as apks and tweaked... Be sold or used in the real world? 

# A: Actually, I don't think that's a big jump at all.

The answer is **yes, but not all tests are equally valuable.**

Think of the tests as sitting on three levels:

### Level 1: Demonstrations
These prove the concept works.

Examples:

- 🌀 Maze
- 🏝️ Island Colony
- 👑 Kingdom Simulator

People might download them, but they're mostly educational.

Value:

```txt
Research
Teaching
Proof of concept
Showcase
```

---

### Level 2: Training Simulators
These can become products.

Examples:

- 🚆 Railway Planning
- ⚡ Energy Grid
- 🏥 Healthcare Allocation
- 🚓 Emergency Response
- 📦 Supply Chain

Potential customers:

```txt
Schools
Universities
Training providers
Consultants
Public sector
```

Value:

```txt
Decision training
Scenario analysis
Workshops
Education
```

---

### Level 3: Decision Support Tools
This is where real money starts appearing.

Examples:

- 🏡 Smart Home Council
- ☀️ Solar Council
- 💰 Budget Council
- 🌱 Garden City Planner
- 🏭 Industrial Planning

These are not games anymore.

The council helps users answer:

```txt
What should I build?
Where should I invest?
Which trade-off is best?
```

That's useful.

---

### The Interesting Part

The thing that might be sellable is **not the railway simulator**.

The thing that might be sellable is:

```txt
Edencell Council Engine
```

A reusable decision-making framework.

The tests are evidence that the engine works in different domains.

Think of it like:

```txt
Unreal Engine
├── Racing game
├── FPS game
├── Flight simulator

Edencell Engine
├── Maze
├── Railway
├── Energy
├── Smart Home
```

The games prove the engine.

The engine becomes the product.

---

### What I Would Watch For

Lots of AI projects accidentally become:

```txt
Fancy voting systems
```

That's not enough.

A customer pays when the system improves:

```txt
Decision quality
Planning quality
Understanding trade-offs
Transparency
```

not because it can vote.

---

### If I were evaluating commercial potential

I'd rank your ideas:

| Test | Real-world potential |
|--------|--------|
| 🌀 Maze | Low |
| 🚆 Railway | Medium |
| ⚡ Energy Grid | High |
| 💰 Budget Council | High |
| 🏡 Smart Home Council | Very High |
| ☀️ Solar Council | Very High |
| 🌱 Garden City Planner | High |
| 🤖 AI Governance Council | Very High |

---

The one that jumps out to me, given your Edencore vision, is actually:

**🏡 Smart Home Council**

Imagine:

```txt
Solon = cost
Lumen = experimentation
Vertex = efficiency
Prism = reliability
Ripple = household preference
```

And the council helps decide:

- when to run appliances
- how to use batteries
- whether to export solar power
- heating choices
- EV charging timing

That's no longer a simulation. That's a real-world decision-support tool.

So yes, I think some of these tests could eventually become paid products. But the likely path is:

```txt
Tests
    ↓
Council Engine
    ↓
Domain-Specific Councils
    ↓
Commercial Applications
```

rather than selling the tests themselves. The tests are the evidence; the engine is the asset.
````

## File: tests/city/css/styles.css
````css
Placeholder
````

## File: tests/city/index.html
````html
Placeholder
````

## File: tests/energy/css/styles.css
````css
Placeholder
````

## File: tests/energy/index.html
````html
Placeholder
````

## File: tests/healthcare/css/styles.css
````css
Placeholder
````

## File: tests/healthcare/index.html
````html
Placeholder
````

## File: tests/maze/css/styles.css
````css
Placeholder
````

## File: tests/maze/index.html
````html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Edencell — Maze Explorer v1.2</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: "Helvetica", sans-serif; }
        html, body { background: #0b0a1a; color: #e0e0ff; height: 100%; width: 100%; overflow: hidden; }
        body { padding: 1vh 3vw; display: flex; flex-direction: column; }
        header { text-align: center; margin-bottom: 0.5vh; }
        h1 { font-size: clamp(16px, 5vw, 20px); color: #80ffe0; }
        .version { font-size: 9px; color: #558888; margin-top: 1px; }
        .subtitle { font-size: 10px; opacity: 0.6; margin-top: 1px; }
        .maze-container { background: #151530; padding: 4px; border-radius: 8px; border: 2px solid #2a2a5a; align-self: center; margin-bottom: 0.8vh; }
        .maze-grid { display: grid; grid-template-columns: repeat(11, min(7.5vw, 24px)); grid-template-rows: repeat(11, min(7.5vw, 24px)); gap: 1px; }
        .cell { width: min(7.5vw, 24px); height: min(7.5vw, 24px); border-radius: 2px; display: flex; align-items: center; justify-content: center; font-size: 11px; }
        .wall { background: #2a2a6a; }
        .path { background: #1a1a3a; }
        .visited { background: #303060; opacity: 0.7; }
        .goal { background: #2a4a3a; border: 2px solid #60ffa0; }
        .council-here { background: #3a3a7a; box-shadow: 0 0 5px rgba(130, 220, 255, 0.5); border-radius: 50%; }
        .council-panel { background: #151530; padding: 6px 8px; border-radius: 8px; border: 2px solid #2a2a5a; flex: 1; display: flex; flex-direction: column; overflow: hidden; min-height: 0; }
        .council-title { font-size: 13px; color: #c0c0ff; margin-bottom: 0.4vh; display: flex; justify-content: space-between; align-items: center; }
        .stats-link { font-size: 10px; color: #77aaff; cursor: pointer; }
        .council-list { display: flex; flex-direction: column; gap: 2px; margin-bottom: 0.4vh; }
        .council-member { padding: 3px 5px; border-radius: 4px; background: #1e1e42; border-left: 3px solid; }
        .member-header { display: flex; justify-content: space-between; align-items: baseline; }
        .member-name { font-weight: bold; font-size: 12px; }
        .member-role { font-size: 9px; opacity: 0.5; }
        .member-advice { font-size: 10px; font-style: italic; margin-top: 1px; }
        .success-rate { font-size: 8px; color: #66cc88; }
        .vote-result { background: #1a1a3a; padding: 3px 6px; border-radius: 4px; margin-bottom: 0.4vh; font-size: 10px; }
        .vote-winner { font-weight: bold; color: #80ffe0; }
        .disagreement { font-size: 9px; color: #ffcc77; margin-top: 1px; font-style: italic; }
        .memory-box { background: #121228; padding: 3px 5px; border-radius: 4px; margin-bottom: 0.4vh; flex: 1; overflow-y: auto; min-height: 30px; max-height: 10vh; }
        .memory-title { font-weight: bold; color: #a0a0ff; font-size: 10px; margin-bottom: 1px; }
        .memory-item { font-size: 9px; padding: 1px 0; }
        .status { text-align: center; padding: 2px; font-size: 10px; color: #90c0ff; margin-bottom: 0.4vh; }
        .controls { display: flex; gap: 6px; flex-shrink: 0; margin-top: 2px; }
        button { flex: 1; padding: 8px; background: #305080; color: white; border: none; border-radius: 6px; font-size: 14px; cursor: pointer; }
        button:active { background: #5070b0; }
        .stats-panel { display: none; background: #121228; padding: 3px 5px; border-radius: 4px; margin-bottom: 0.4vh; font-size: 9px; }
        .stats-panel.show { display: block; }
        .stat-row { display: flex; justify-content: space-between; padding: 1px; }
    </style>
</head>
<body>
    <header>
        <h1>🌀 EDENCELL — MAZE EXPLORER</h1>
        <div class="version">v1.2 — Multi-Route Council System</div>
        <p class="subtitle">Multiple paths · Real choices · Honest stats</p>
    </header>
    <div class="maze-container"><div class="maze-grid" id="maze"></div></div>
    <div class="council-panel">
        <div class="council-title"><span>🏛️ The Council</span><span class="stats-link" onclick="toggleStats()">📊 Stats</span></div>
        <div class="stats-panel" id="stats-panel"><div style="font-weight:bold; color:#a0a0ff; margin-bottom:2px;">Success Rates</div><div id="stats-content"></div></div>
        <div class="council-list" id="council-members"></div>
        <div class="vote-result" id="vote-result">Waiting for first vote...</div>
        <div class="memory-box"><div class="memory-title">📋 Memory — Path & Decisions</div><div id="memory-list">No moves yet...</div></div>
        <div class="status" id="status">Ready — Tap below to begin</div>
        <div class="controls"><button onclick="exploreStep()">🚶 Step Forward</button><button onclick="resetMaze()">🔄 Reset</button></div>
    </div>
<script>
// 11×11 MAZE — Multiple valid routes to centre
const MAZE_LAYOUT = [
    ['W','W','W','W','W','W','W','W','W','W','W'],
    ['W','P','P','P','W','P','P','P','P','P','W'],
    ['W','P','W','P','W','P','W','W','W','P','W'],
    ['W','P','W','P','P','P','P','P','W','P','W'],
    ['W','P','W','W','W','P','W','P','W','P','W'],
    ['W','P','P','P','P','G','P','P','P','P','W'],
    ['W','P','W','P','W','P','W','W','W','P','W'],
    ['W','P','W','P','P','P','W','P','P','P','W'],
    ['W','P','W','P','W','P','W','P','W','P','W'],
    ['W','P','P','P','W','P','P','P','P','P','W'],
    ['W','W','W','W','W','W','W','W','W','W','W'],
];
const DIRECTIONS = [
    { key: 'N', dx: 0, dy: -1, name: 'North' },
    { key: 'S', dx: 0, dy: 1, name: 'South' },
    { key: 'W', dx: -1, dy: 0, name: 'West' },
    { key: 'E', dx: 1, dy: 0, name: 'East' }
];
const COUNCIL = [
    { id: 0, name: "Solon", emoji: "🐚", color: "#ffb060", role: "What's possible?", vote: [], advice: "", correct: 0, total: 0 },
    { id: 1, name: "Lumen", emoji: "✨", color: "#c0a0ff", role: "Explore new ground", vote: [], advice: "", correct: 0, total: 0 },
    { id: 2, name: "Vertex", emoji: "🌿", color: "#5fd08a", role: "Toward centre", vote: [], advice: "", correct: 0, total: 0 },
    { id: 3, name: "Prism", emoji: "💎", color: "#ffc857", role: "Avoid backtracking", vote: [], advice: "", correct: 0, total: 0 },
    { id: 4, name: "Ripple", emoji: "🌊", color: "#ff7ea8", role: "Tie-breaker", vote: [], advice: "", correct: 0, total: 0 }
];
let position = { x: 1, y: 1 }, goal = { x: 5, y: 5 }, visited = new Set(), pathLog = [], pathHistory = [], steps = 0, statsOpen = false, lastVoteResult = null;
function posKey(x, y) { return `${x},${y}`; }
function getAvailableMoves() {
    const moves = [];
    DIRECTIONS.forEach(d => {
        const nx = position.x + d.dx, ny = position.y + d.dy;
        if (nx >= 0 && nx < 11 && ny >= 0 && ny < 11 && MAZE_LAYOUT[ny][nx] !== 'W')
            moves.push({ ...d, nx, ny, visited: visited.has(posKey(nx, ny)) });
    });
    return moves;
}
function distanceToGoal(x, y) { return Math.abs(x - goal.x) + Math.abs(y - goal.y); }
function castVotes(moves) {
    // Solon: all open paths
    COUNCIL[0].vote = moves.map(m => m.key);
    COUNCIL[0].advice = `${moves.length} paths open`;

    // Lumen: prefers unvisited — 20% curiosity override
    const newMoves = moves.filter(m => !m.visited);
    const visitedMoves = moves.filter(m => m.visited);
    if (newMoves.length && Math.random() < 0.25 && newMoves.length < moves.length) {
        // Sometimes deliberately pick second-best to explore
        const alt = newMoves.length > 1 ? newMoves[Math.floor(Math.random()*newMoves.length)] : newMoves[0];
        COUNCIL[1].vote = [alt.key];
        COUNCIL[1].advice = `Curious — trying ${alt.name}`;
    } else if (newMoves.length) {
        COUNCIL[1].vote = newMoves.map(m => m.key);
        COUNCIL[1].advice = `New ground: ${newMoves.map(m=>m.name).join(', ')}`;
    } else {
        COUNCIL[1].vote = moves.map(m => m.key);
        COUNCIL[1].advice = "All paths explored";
    }

    // Vertex: sort by distance to goal, prefer closer
    const sortedByDist = [...moves].sort((a,b) => distanceToGoal(a.nx, a.ny) - distanceToGoal(b.nx, b.ny));
    const bestDist = sortedByDist[0].visited ? '(already seen)' : '';
    COUNCIL[2].vote = sortedByDist.slice(0, 2).map(m => m.key);
    COUNCIL[2].advice = `Closer: ${sortedByDist[0].name} ${bestDist}`;

    // Prism: prefers NOT visited
    if (newMoves.length) {
        COUNCIL[3].vote = newMoves.map(m => m.key);
        COUNCIL[3].advice = "Avoid retracing";
    } else {
        COUNCIL[3].vote = moves.map(m => m.key);
        COUNCIL[3].advice = "Only familiar paths";
    }

    // Ripple: defaults to Vertex's preference
    COUNCIL[4].vote = [sortedByDist[0].key];
    COUNCIL[4].advice = `Favouring: ${sortedByDist[0].name}`;

    return tallyVotes(moves);
}
function tallyVotes(moves) {
    const voteCount = { N:0, S:0, W:0, E:0 }, breakdown = {};
    COUNCIL.forEach(m => {
        m.vote.forEach(k => { voteCount[k]++; if (!breakdown[k]) breakdown[k] = []; breakdown[k].push(m.name); });
    });
    let maxV = 0, winners = [];
    Object.entries(voteCount).forEach(([k,v]) => { if (v>maxV) {maxV=v; winners=[k];} else if (v===maxV) winners.push(k); });
    const winnerKey = winners.length === 1 ? winners[0] : COUNCIL[4].vote[0];
    const winner = moves.find(m => m.key === winnerKey);
    const disagreed = COUNCIL.filter(m => !m.vote.includes(winnerKey)).map(m => m.name);
    return { voteCount, breakdown, winner, winnerKey, disagreed, maxVotes: maxV };
}
function drawMaze() {
    const grid = document.getElementById('maze'); grid.innerHTML = '';
    for (let y=0;y<11;y++) {
        for (let x=0;x<11;x++) {
            const c = document.createElement('div'); c.className = 'cell';
            const isVis = visited.has(posKey(x,y)), isHere = position.x===x&&position.y===y, isGoal = MAZE_LAYOUT[y][x]==='G', isWall = MAZE_LAYOUT[y][x]==='W';
            if (isWall) c.classList.add('wall');
            else if (isGoal) { c.classList.add('goal'); c.innerHTML='⭐'; }
            else if (isHere) { c.classList.add('council-here'); c.innerHTML='🏛️'; }
            else if (isVis) { c.classList.add('visited'); c.innerHTML='·'; }
            else c.classList.add('path');
            grid.appendChild(c);
        }
    }
}
function drawCouncil() {
    const list = document.getElementById('council-members'); list.innerHTML = '';
    COUNCIL.forEach(m => {
        const div = document.createElement('div'); div.className='council-member'; div.style.borderLeftColor=m.color;
        const rate = m.total ? Math.round((m.correct/m.total)*100) : '--';
        div.innerHTML = `
            <div class="member-header">
                <span class="member-name" style="color:${m.color}">${m.emoji} ${m.name}</span>
                <span class="success-rate">${rate}%</span>
            </div>
            <div class="member-role">${m.role}</div>
            <div class="member-advice">"${m.advice}"</div>
        `;
        list.appendChild(div);
    });
}
function drawVoteResult(result) {
    const el = document.getElementById('vote-result');
    el.innerHTML = `
        <div class="vote-winner">🗳️ ${result.winner.name} wins (${result.maxVotes} votes)</div>
        <div style="font-size:9px; margin-top:1px;">
            N:${result.voteCount.N} S:${result.voteCount.S} W:${result.voteCount.W} E:${result.voteCount.E}
        </div>
        ${result.disagreed.length ? `<div class="disagreement">Disagreed: ${result.disagreed.join(', ')}</div>` : ''}
    `;
}
function drawMemory() {
    const el = document.getElementById('memory-list');
    el.innerHTML = pathLog.length ? pathLog.map((p,i)=>`<div class="memory-item">${i+1}. ${p}</div>`).join('') : 'No moves yet...';
    el.scrollTop = el.scrollHeight;
}
function drawStats() {
    const el = document.getElementById('stats-content');
    el.innerHTML = COUNCIL.map(m => {
        const pct = m.total ? Math.round((m.correct/m.total)*100) : '--';
        return `<div class="stat-row"><span>${m.emoji} ${m.name}</span><span>${m.correct}/${m.total} · ${pct}%</span></div>`;
    }).join('');
}
function toggleStats() {
    statsOpen = !statsOpen;
    document.getElementById('stats-panel').classList.toggle('show', statsOpen);
    if (statsOpen) drawStats();
}
function updateStatsForMove(chosenKey) {
    COUNCIL.forEach(m => {
        m.total++;
        if (m.vote.includes(chosenKey)) m.correct++;
    });
}
function exploreStep() {
    steps++;
    visited.add(posKey(position.x, position.y));
    pathHistory.push({...position});
    const moves = getAvailableMoves();
    if (!moves.length) { document.getElementById('status').textContent = "❌ Dead end! Reset to try again."; return; }
    lastVoteResult = castVotes(moves);
    updateStatsForMove(lastVoteResult.winnerKey);
    position.x = lastVoteResult.winner.nx;
    position.y = lastVoteResult.winner.ny;
    pathLog.push(`Moved ${lastVoteResult.winner.name}`);
    if (position.x === goal.x && position.y === goal.y) {
        document.getElementById('status').innerHTML = `🎉 REACHED CENTRE in ${steps} steps!`;
        pathLog.push(`✅ ARRIVED — Path length: ${steps}`);
    } else {
        document.getElementById('status').textContent = `Step ${steps}: ${lastVoteResult.winner.name}`;
    }
    drawAll();
}
function resetMaze() {
    position = {x:1, y:1}; visited.clear(); pathLog=[]; pathHistory=[]; steps=0; lastVoteResult=null;
    COUNCIL.forEach(m=>{m.vote=[];m.advice='Ready';m.correct=0;m.total=0;});
    document.getElementById('status').textContent = "Ready — Tap 'Step Forward' to begin";
    document.getElementById('vote-result').innerHTML = "Waiting for first vote...";
    statsOpen = false; document.getElementById('stats-panel').classList.remove('show');
    drawAll();
}
function drawAll() {
    drawMaze();
    drawCouncil();
    if (lastVoteResult) drawVoteResult(lastVoteResult);
    drawMemory();
    if (statsOpen) drawStats();
}
drawAll();
</script>
</body>
</html>
````

## File: tests/railway/css/styles.css
````css
Placeholder
````

## File: tests/railway/docs/definition.md
````markdown
# Railway Testbed

The Railway Testbed is the first domain implementation of Edencell Core.

Its purpose is not to find a single correct answer.

Its purpose is to explore how multiple perspectives negotiate trade‑offs within a railway planning environment.

## Railway Councillor Interpretation

The five immutable Edencell councillors express their fundamental roles within the railway planning domain:

- 🐚 **Solon** — Generates all possible new routes, upgrades, and service options
- ✨ **Lumen** — Explores underserved communities, neglected branch lines, and experimental services
- 🌿 **Vertex** — Prioritises network value, capacity, reliability, and long‑term strategic direction
- 💎 **Prism** — Recalls past projects, delays, cost overruns, successful investments, and historical patterns
- 🌊 **Ripple** — Balances competing priorities: cost vs benefit, rural vs urban, short‑term vs long‑term

## Success Evaluation

The Railway Testbed evaluates outcomes using domain‑specific criteria.

Possible measures include:

- Population served
- Network connectivity
- Construction cost
- Reliability
- Community benefit
- Long‑term strategic value

The evaluation system determines which councillors contributed to a successful outcome.

Edencell Core then updates reputation from that evaluation.

The council does not reward popularity.
The council rewards contribution to successful outcomes.

## Relationship to Edencell Core

The Railway Testbed imports Edencell Core exactly as it is.

It never duplicates core voting, reputation, memory, or storage logic.

Railway supplies only:

- Railway‑specific data
- Railway‑specific decision options
- Railway‑specific outcome evaluation
- Railway‑specific user interface
````

## File: tests/railway/docs/railway‑scenarios.md
````markdown
# Railway Testbed — Scenario List

These are the planning problems that the Edencell Council will debate.

Each scenario contains genuine trade‑offs.
There is no universally “perfect” answer.
The outcome evaluation decides which perspectives actually produced a successful result.

## Scenario 1: Branch Line Reopening
**Question:** Should we reopen a neglected rural branch line?

**Perspectives:**
- **Solon:** Several different reopening options: full, limited, seasonal, or heritage service
- **Lumen:** This would reconnect an underserved rural community
- **Vertex:** The projected passenger numbers are low; the return on investment is poor
- **Prism:** Previous similar reopenings have sometimes failed due to running costs
- **Ripple:** We need to balance social benefit against limited budget

## Scenario 2: New Station
**Question:** Should we build a brand‑new station on an existing main line?

**Perspectives:**
- **Solon:** Station could be placed at several possible locations
- **Lumen:** Opens up a new residential development zone
- **Vertex:** Slows down fast through‑trains and reduces line capacity
- **Prism:** New stations can sometimes reduce journey reliability
- **Ripple:** Balance growth against speed for existing long‑distance travellers

## Scenario 3: Electrification
**Question:** Should we electrify an existing diesel‑powered route?

**Perspectives:**
- **Solon:** Full electrification, partial electrification, or bi‑mode rolling stock instead
- **Lumen:** Reduces local air pollution along the corridor
- **Vertex:** Very high upfront capital cost, but lower long‑term running costs
- **Prism:** Major engineering projects often run over budget and over schedule
- **Ripple:** Balance environmental benefit against immediate construction budget

## Scenario 4: Track Doubling
**Question:** Should we double a single‑track bottleneck section?

**Perspectives:**
- **Solon:** Full doubling, or shorter passing loops at strategic points
- **Lumen:** Could allow new local stopping services
- **Vertex:** Greatly improves line capacity, reliability, and resilience
- **Prism:** Land acquisition and civil engineering can be extremely disruptive
- **Ripple:** Balance capacity improvement against construction disruption

## Scenario 5: Service Frequency
**Question:** Should we increase the frequency of local passenger services?

**Perspectives:**
- **Solon:** 2‑trains‑per‑hour, hourly, or peak‑only enhancement
- **Lumen:** Makes public transport much more attractive for everyday journeys
- **Vertex:** Requires extra rolling stock, drivers, and ongoing operating cost
- **Prism:** Increased frequency can sometimes create knock‑on delays
- **Ripple:** Balance improved service against the ongoing operational budget
````

## File: tests/railway/src/evaluation.js
````javascript
/**
 * Railway Testbed — Outcome Evaluation
 *
 * This is DOMAIN‑SPECIFIC logic.
 *
 * It judges which councillors contributed to a successful railway planning outcome.
 *
 * This evaluation object is then passed into Edencell Core's updateReputation().
 */

/**
 * Evaluate the result of a railway planning decision
 * @param {Object} scenario
 * @param {string} chosenOption
 * @param {Object} realWorldResult
 * @returns {Object} evaluation — { supportedKeys: string[] }
 */
export function evaluateRailwayOutcome(scenario, chosenOption, realWorldResult) {
    const supportedKeys = [];

    // Solon: if the chosen option was one of the possibilities that Solon generated
    if (realWorldResult.optionWasViable) {
        supportedKeys.push('solon');
    }

    // Lumen: if the decision improved service to underserved communities
    if (realWorldResult.underservedCommunityBenefit > 0.6) {
        supportedKeys.push('lumen');
    }

    // Vertex: if network capacity, reliability, or long‑term value improved
    if (realWorldResult.networkValue > 0.6) {
        supportedKeys.push('vertex');
    }

    // Prism: if we avoided repeating a known historical mistake
    if (realWorldResult.avoidedPastFailure) {
        supportedKeys.push('prism');
    }

    // Ripple: if competing priorities were successfully balanced
    if (realWorldResult.balanceScore > 0.6) {
        supportedKeys.push('ripple');
    }

    return {
        supportedKeys
    };
}
````

## File: tests/railway/src/ui.js
````javascript
import { createCouncil } from '../../../core/council.js';
import { determineOutcome } from '../../../core/voting.js';
import { updateReputation } from '../../../core/reputation.js';
import { evaluateRailwayOutcome } from './evaluation.js';

let council = createCouncil();

function renderCouncillors() {
    const container = document.getElementById('councillorList');
    container.innerHTML = '';

    council.forEach(c => {
        container.innerHTML += `
        <div class="councillor">
            <strong>${c.emoji} ${c.name}</strong><br/>
            Weight: ${c.weight.toFixed(3)}<br/>
            Supported: ${c.performance.supported} / ${c.performance.total}
        </div>`;
    });
}

document.getElementById('runSimulationBtn').onclick = function() {
    // Councillor votes for this scenario
    council = council.map(c => {
        if(c.key === 'lumen') return { ...c, vote: 'limited_seasonal' };
        if(c.key === 'vertex') return { ...c, vote: 'do_not_reopen' };
        return { ...c, vote: 'limited_seasonal' };
    });

    const outcome = determineOutcome(council);

    const realWorldResult = {
        optionWasViable: true,
        underservedCommunityBenefit: 0.72,
        networkValue: 0.41,
        avoidedPastFailure: true,
        balanceScore: 0.65
    };

    const evaluation = evaluateRailwayOutcome(null, outcome, realWorldResult);
    council = updateReputation(council, evaluation);

    document.getElementById('simulationResult').innerHTML = `
        <strong>Chosen Option:</strong> Limited Seasonal Reopening<br/>
        <strong>Supported Councillors:</strong> ${evaluation.supportedKeys.join(', ')}
    `;

    renderCouncillors();
};

renderCouncillors();
````

## File: tests/railway/capacitor.config.js
````javascript
module.exports = {
  appId: 'org.edencell.railway',
  appName: 'Edencell Railway Testbed',
  webDir: 'dist'
};
````

## File: tests/railway/index.html
````html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Edencell — Railway Testbed</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: sans-serif; }
        body { padding: 20px; background: #f4f6f8; color: #222; }
        h1, h2, h3 { margin-bottom: 12px; }
        .panel { background: white; padding: 16px; border-radius: 10px; margin-bottom: 16px; box-shadow: 0 2px 6px rgba(0,0,0,0.08); }
        .councillor { padding: 10px; margin: 8px 0; border-left: 4px solid #4477aa; background: #f8fafc; }
        button { padding: 10px 16px; font-size: 16px; cursor: pointer; }
    </style>
</head>
<body>
    <h1>🚆 Edencell Railway Testbed</h1>

    <div class="panel">
        <h2>Current Councillor Weights</h2>
        <div id="councillorList"></div>
    </div>

    <div class="panel">
        <h2>Scenario: Branch Line Reopening</h2>
        <p>Should we reopen this neglected rural branch line?</p>
        <button id="runSimulationBtn">Run Simulation</button>
    </div>

    <div class="panel">
        <h2>Simulation Result</h2>
        <div id="simulationResult"></div>
    </div>

    <script type="module" src="src/ui.js"></script>
</body>
</html>
````

## File: tests/railway/package.json
````json
{
  "name": "edencell-railway",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "clean": "rm -rf dist",
    "build": "npm run clean && mkdir -p dist/src dist/core dist/css && cp index.html dist/index.html && cp -r src/* dist/src/ && cp -r css/* dist/css/ && cp -r ../../core/* dist/core/",
    "cap:add": "npx cap add android",
    "cap:sync": "npx cap sync",
    "cap:open": "npx cap open android"
  },
  "dependencies": {
    "@capacitor/core": "^6.0.0"
  },
  "devDependencies": {
    "@capacitor/android": "^6.0.0",
    "@capacitor/cli": "^6.0.0"
  }
}
````

## File: CHANGELOG.md
````markdown
# Changelog

## v1.2.0 — Multi-Route Council
- 11×11 maze with multiple valid paths
- Honest participation-based reputation (not just "toward goal")
- Curiosity mechanism: Lumen occasionally explores (25% chance)
- Disagreement tracking visible in UI
- Mobile-optimised layout
- Status: ✅ Stable

## v1.1.2 — Voting System
- Shifted from pipeline filter → actual voting majority
- Each councillor has independent voice
- Basic participation statistics

## v1.0 — Initial Prototype
- Single-path maze
- Sequential advice pipeline
- Concept demonstration only
````

## File: README.md
````markdown
# Edencell — Council Lab

A lightweight multi-agent decision architecture.

## What Is This?

Edencell isn't a game. It's a **governance pattern**: a small group of specialist agents that debate, vote, and collectively decide how to navigate a problem space. The maze is simply the simplest test environment. The architecture applies anywhere multiple values need balancing.

## The Council

| Agent | Role | Value Priority |
|-------|------|----------------|
| 🐚 Solon | What's possible? | Rules & constraints |
| ✨ Lumen | Explore new ground | Discovery & curiosity |
| 🌿 Vertex | Toward the goal | Direction & efficiency |
| 💎 Prism | Avoid repetition | Pattern & memory |
| 🌊 Ripple | Tie-breaker | Consensus & balance |

## How It Works

1. **Environment** presents options
2. Each agent expresses a preference
3. All votes are counted — majority wins
4. Disagreements are recorded
5. Action is taken and remembered
6. Reputation updates based on participation in outcomes

## Core Principles

- **Transparent decisions** — see who argued for what
- **No single authority** — consensus emerges
- **Reputation over time** — better counsel carries more influence
- **Local, lightweight** — no massive model required

## Status

**v1.2.0** — Working prototype. Voting, memory, disagreement tracking, and basic reputation operational.

## Next Steps

See **ROADMAP.md** for weighted reputation, multiple goals, and persistent memory.
````

## File: ROADMAP.md
````markdown
# Development Roadmap

## 🎯 v1.3 — Weighted Reputation
- [ ] Each councillor gains an influence weight
- [ ] Successful outcomes increase their authority
- [ ] Poor outcomes reduce their influence
- [ ] Votes are no longer one-person-one-vote — trusted voices carry more weight
- [ ] The council learns *who* to listen to, not just what to do

## 🎯 v1.4 — Multiple Competing Goals
- [ ] Replace single destination with several values: Knowledge, Safety, Energy, Progress
- [ ] Each councillor advocates for their priority value
- [ ] System chooses *which goal matters most* in each moment
- [ ] Enables trade-off decisions: "Is exploring worth the energy cost?"

## 🎯 v1.5 — Persistent Memory
- [ ] Store visited paths and reputation history via localStorage
- [ ] Reset doesn't erase experience — the council truly remembers
- [ ] Runs become episodes in a longer learning history

## 🚫 Not Yet
- Backend, database, cloud auth, multi-user — deferred until core architecture proves valuable
````
