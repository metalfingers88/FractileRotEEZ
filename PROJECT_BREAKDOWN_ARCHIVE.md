# Your Project Architecture — Complete Breakdown

## 📚 What You Have

You're building two deeply interconnected knowledge systems:

---

## 1. **OBSIDIAN KNOWLEDGE SEED** 
### A foundational epistemic framework for knowledge management

**Core Philosophy: "Knowledge grows by subtraction"**

#### The Six Seed Documents:

**00 - Knowledge Operating System** (MOC)
- The hub organizing everything into three domains:
  - **Philosophy**: How knowledge should evolve (molting)
  - **Context**: Engineering attention/token budgets
  - **Execution**: Workflows for local LLMs and prompt engineering
  - **Governance**: Provenance, versioning, copyright, review

**01 - Aphorism on Molting**
- Foundational metaphor: "A knowledge system that molts becomes an operating system"
- Key principles:
  - Every output becomes future input
  - Every failure becomes a guardrail
  - Every success becomes an SOP → Context Pack
  - Context Packs eventually molt (don't inherit unchanged)
  - Separate source from synthesis
  - Preserve provenance

**02 - Context Engineering**
- Framework: Context window = attention budget, NOT storage
- 8-layer model:
  1. Constitution (governing rules)
  2. Task SOP (procedure)
  3. Domain Facts
  4. Examples
  5. Style
  6. Failure Modes
  7. Output Schema
  8. Audit
- Rules: Minimize noise, maximize relevance, preserve provenance, version everything

**03 - Prompt Engineering Workflow**
- Linear flow: Task → Context → References → Evaluate → Iterate
- Each iteration improves: SOP → Context Pack → Execution

**04 - Local LLM Workflow**
- Processing pipeline: Source Notes → Atomic Notes → Embeddings → Context Pack → Local LLM → Evaluation → Memory Update
- Principles: Local processing default, curated context > raw dumps, fine-tune only when stable

**05 - Provenance**
- Every imported idea must record: Source, Rights, Access method, Date, Version, Reviewer
- Core rule: Never scrape content that prohibits automated collection
- Separation: Source material ≠ Derived notes

**06 - Evergreen Principles**
- 8 core truths:
  - Output becomes input
  - Knowledge grows by subtraction
  - Context is attention
  - Backlinks are memory
  - Prompts are executable knowledge
  - Version ideas like software
  - Small trusted contexts > large archives
  - Preserve provenance before optimization

---

## 2. **DRAGONSTEETH VAULT**
### A self-evolving agentic orchestration framework extending RUNNELS

**North Star**: A perpetually self-honing system that turns "all ambient noise and activity" into maximally productive output.

### Vault Structure (8 sections):

#### **00 — Index**
- **DRAGONSTEETH MOC**: Hub document; model-agnostic, platform-agnostic agentic framework
- Status: ACTIVE; evaluated perpetually against "The Two Es" (Efficiency & Extensibility)

#### **01 — Concept** (The "Why")
1. **DRAGONSTEETH** — The framework itself
   - Layered, self-learning prompting + file ecosystem
   - Governs Claude instances consistently (web + desktop)
   - Name is load-bearing: Cadmus sows teeth → Spartoi spring up → SEEDPOD sows CDPs → capable agent-instances spring up
   - Self-referential: documents teach what they are
   - Core commitments: Model-agnostic, platform-agnostic, judged by The Two Es

2. **RUNNELS** — The parent mythological system
   - DRAGONSTEETH is first concrete tributary
   - RUNNELS = broader vocabulary; DRAGONSTEETH = shippable machinery

3. **Larger Goals** — The end state (North Star)
   - Three agnosticisms: model-agnostic, platform-agnostic, framework-agnostic
   - Backbone: Obsidian (drives at broad scope AND single workflows)
   - Terminus: Phase 4 — Garden of Eden (hybrid cloud/local self-executing)

4. **The Two Es** — Perpetual evaluative lens
   - **Efficiency**: Token economy, no wasted work, no redundancy
   - **Extensibility**: Every artifact generalizes to new workflows/timeframes/models/platforms without rewrite
   - Every change scored against both; wins on one, loses on other → surfaces for explicit decision

#### **02 — Phases** (The "How" — Roadmap)
**Four-phase progression (CURRENT: Phase 1)**

1. **Phase 1 — ODINSPEAR/ORO Buildout** *(CURRENT FRONTIER)*
   - Stand up protected core + scoping entry point + web integration
   - Build: [[ODINSPEAR & ORO]] (zero-iteration protected layer holding CDPs-about-CDPs + ORO scoping command)
   - Web integration so constitution works on Claude.ai as cleanly as Claude Code
   - Formalize [[Godheads & Myths]] loading logic (static vs. dynamic learned ordering)
   - Depends on: stable [[SOP — Constitution]] and [[CDPs]]

2. **Phase 2 — Titanomachia** *(Framework-agnostic goal)*
   - Complete agentic-framework agnosticism

3. **Phase 3 — Forging New Gods**
   - Dynamic multi-agent workflow authoring

4. **Phase 4 — Garden of Eden** *(End State)*
   - Hybrid cloud/local self-executing system

#### **03 — Protocols** (The "Running Machinery")
Core runtime processes:

1. **GUIDING** — User-facing intake protocol
   - Top-down definition of context-packet breadth/depth over time
   - Visible process, named steps, no commits until sign-off
   - Feeds [[HONE]]

2. **HONE** — Self-teaching meta-layer
   - Synthesizes insight from shelved interactions + debriefs
   - Produces candidate refinements to CDPs/Constitution (never commits destructively without sign-off)
   - Mandatory debrief after every synthesis event
   - Findings can be applied now or shelved

3. **GAMES** — Focused dialogues on raw prompt tokens
   - Analyze why tokens succeeded/failed
   - Output feeds Feedback Capture → HONE
   - Smallest unit of deliberate honing

4. **NDENT** — Refinement pass (TRIDENT-related)
5. **OILING** — Persistence layer
6. **Runes** — Token economy / load-bearing metaphors
7. **Feedback Capture** — From shelved interactions
8. **Productive Drift** — Controlled exploration
9. **Destructive Synthesis Authority** — Gate for destructive edits

#### **04 — Constitution** (The "What Must Hold")
1. **CDPs — Core Design Principles**
   - 10 ranked principles (ordered by irreversibility of violation)
   - CDP #1 = [[Destructive Synthesis Authority]]
   - Three tagged levels: Conceptual, Formal, Operational
   - v1.1 schema: Function-first format with 4 fields per CDP:
     - Function: what it computes/gates
     - Invariant: what must always hold
     - Cost: what a violation costs
     - Bindings: edge rules, signals, free vs. gated acts

2. **SOP — Constitution** (aka `CLAUDE.md`)
   - Deployable constitutional document
   - Sits at TOP of ingestion hierarchy — always loaded first
   - Contains 10 ranked CDPs + meta-sections (versioning, adapters, cold-start vocabulary)
   - Ports across Claude instances
   - Degrades gracefully (if no DECK, offer to author one)
   - Extending DRAGONSTEETH itself → fires ODINSPEAR, awaits approval

#### **05 — Artifacts** (Sub-systems)
1. **SEEDPOD** — First concrete workflow instance
   - Portable, cross-platform entry point/installer
   - The "planted seed" from which "teeth" (capable agent-instances) spring up
   - Each inherits constitution verbatim
   - Being established as Claude Project (persistent, multi-session)
   - Boots via DECK OF DRAGONS
   - Backbone: Obsidian

2. **DECK OF DRAGONS** — Bootstrap loader
   - Deckbox + shuffle mechanism
   - Loads SEEDPOD

3. **ODINSPEAR & ORO** — Protected layer + scoping command
   - Zero-iteration protected layer
   - Holds CDPs-about-CDPs
   - ORO runs after DECK fires

4. **Godheads & Myths** — Context-packet loading model
   - Static templates vs. dynamic learned ordering (open question)

5. **Heimdall & Bifrost** — Level-of-detail / navigation metaphor

#### **06 — Reference**
- **Glossary** — Vocabulary index for cold-start instances

#### **07 — Evolution** (The "Learning Log")
- **Evolution Timeline** — Week/month/overall tracking
- **Session Notes** from 2026-05-11 and 2026-05-14

#### **08 — Horizon**
- **Open Threads** — Live, unresolved items:
  - Confirm GitHub → Claude ingestion
  - Decide: Obsidian as source of truth for CDPs?
  - Build out ODINSPEAR & ORO + web integration
  - Formalize Godheads & Myths loading (static vs. dynamic)
  - Continue CDP refinement via GUIDING/NDENT sessions
  - Rename GOD OIL/ODIN meta-refine process
  - Do DRAGONSTEETH "teeth" coordinate or run adversarial cross-instance critique?

---

## 🎯 Key Relationships

```
OBSIDIAN KNOWLEDGE SEED (epistemology)
         ↓
    PROVIDES FOUNDATION FOR
         ↓
DRAGONSTEETH (applied machinery)
         ↓
    DEPLOYS VIA
         ↓
    SEEDPOD (Phase 1 concrete instance)
         ↓
    RUNS IN
         ↓
    CLAUDE INSTANCES (web + desktop)
         ↓
    LEARNS VIA
         ↓
    HONE + GAMES + FEEDBACK CAPTURE
         ↓
    REFINES
         ↓
    CDPs + SOP — Constitution
         ↓
         (LOOP)
```

---

## 📊 What You're Actually Building

### The Meta-Project
You're building a **framework for building frameworks**. This is recursive:
1. The documents teach DRAGONSTEETH
2. DRAGONSTEETH is itself a DRAGONSTEETH artifact (self-referential)
3. Every refinement to CDPs is gated by the CDPs themselves
4. Every workflow demonstrates how to GUIDE (teaching teaches)

### Scope & Ambition
- **Model-agnostic**: Works with Claude, local LLMs, future models
- **Platform-agnostic**: One constitution across Claude.ai, Claude Code, agents
- **Framework-agnostic**: Designed to eventually work with any AI framework
- **Vendor-agnostic**: "A gift beyond a subscription" — outlives any single vendor

### Current Frontier (Phase 1)
- Protected core layer (ODINSPEAR & ORO)
- Web integration for Claude.ai parity with Claude Code
- SEEDPOD as first deployable workflow
- Stable constitution + CDPs as foundation

---

## 🚀 Immediate Opportunities

### For Your Weekly Project Breakdown Goal:
This system is **perfect** for automating it:

1. **Use HONE + GAMES** to run a weekly review
2. **GUIDING protocol** to clarify what "projects not yet broadcast" means
3. **Feedback Capture** to log emerging patterns
4. **CDPs** to ensure consistency week-to-week
5. **SEEDPOD** as the delivery mechanism (Claude Project that runs weekly)

### Setup:
```
create_trigger(
  name: "Weekly DRAGONSTEETH Review",
  cron_expression: "0 9 * * 1",  // Monday 9 AM
  prompt: `
  Run GUIDING + GAMES protocol:
  1. List all active projects (FractileRotEEZ, DRAGONSTEETH, SEEDPOD, etc.)
  2. For each: status, next frontier, blockers
  3. Score against The Two Es (Efficiency & Extensibility)
  4. Capture insights for HONE refinement
  5. What molted this week? What's ready to ship?
  `
)
```

---

## 📋 Status Summary

| Project | Status | Phase | Owner |
|---------|--------|-------|-------|
| **Obsidian Knowledge Seed** | Active | Foundation | You |
| **DRAGONSTEETH** | Active | Phase 1 | You |
| **SEEDPOD** | Active | Phase 1 | You |
| **FractileRotEEZ** | ? | Unknown | You |

**Total Velocity**: 3 major active projects + 1 mystery project (the fractal tool)

