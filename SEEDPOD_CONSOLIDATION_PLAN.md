# SEEDPOD Consolidation Plan
## Unifying puff, dragteef, dt into ONE canonical entry point

---

## Current State (Fragmented)
```
puff/           (May 13) - "the magic draong" - MOST RECENT
dragteef/       (May 8)  - DRAGONSTEETH variant
dt/             (May 7)  - PowerShell automation
                + 1 open issue on puff
```

**Problem**: Three micro-repos, zero public context, unclear relationships.

---

## End State (Consolidated)
```
SEEDPOD/                    ← THE ONE CANONICAL ENTRY POINT
├── .claude/
│   ├── settings.json       ← Claude Code configuration
│   ├── agents/             ← Custom DRAGONSTEETH agents
│   └── hooks/              ← Session start/stop hooks
├── CLAUDE.md               ← THE CONSTITUTION (SOP — Constitution v1.0)
├── README.md               ← Public-facing entry
├── DECK-OF-DRAGONS.md      ← Bootstrap loader documentation
├── CDPs.md                 ← Core Design Principles
├── DRAGONSTEETH-META/      ← Framework documentation
│   ├── Concept/
│   ├── Phases/
│   ├── Protocols/
│   ├── Constitution/
│   └── Artifacts/
├── WORKFLOWS/              ← Deployable workflow instances
│   ├── weekly-review/      ← Your weekly project breakdown
│   ├── hone-protocol/      ← Self-teaching meta-layer
│   ├── games-session/      ← Focused token refinement
│   └── [future workflows]
├── TEMPLATES/              ← Re-usable agent templates
│   ├── ODINSPEAR.template.md
│   ├── agent-bootstrap.md
│   └── [agent templates]
├── puff-archive/           ← Former puff/ consolidated
├── dragteef-archive/       ← Former dragteef/ consolidated
├── dt-automation/          ← Former dt/ PowerShell scripts
└── .gitignore
```

---

## Architecture Design

### Layer 1: Constitution (Immutable)
**File**: `CLAUDE.md`
- The SOP — Constitution from your vault
- 10 ranked CDPs (ordered by irreversibility of violation)
- Meta-sections: versioning, adapters, cold-start vocabulary
- **NEVER modified destructively without Destructive Synthesis Authority**
- Always loaded first in any instance

### Layer 2: Bootstrap (DECK OF DRAGONS)
**File**: `DECK-OF-DRAGONS.md`
- The bootstrap loader mechanism
- Defines: boot order, signal order, what fires when
- References: ODINSPEAR & ORO (protected layer)
- Determines: which protocols activate first (GUIDING, HONE, GAMES)

### Layer 3: Framework Documentation (Reference)
**Directory**: `DRAGONSTEETH-META/`
- The full vault structure, organized for navigation
- Concept, Phases, Protocols, Constitution, Artifacts, Reference, Evolution, Horizon
- Self-contained; can be read in isolation
- Every file is a potential cold-start reference

### Layer 4: Workflows (Deployable)
**Directory**: `WORKFLOWS/`
- Concrete, runnable instances of the framework
- Each is a self-contained sub-project with:
  - Prompt/instruction file
  - SOP (Standard Operating Procedure)
  - Input schema
  - Output schema
  - Integration notes
  - Example runs

**Example: `WORKFLOWS/weekly-review/`**
```
weekly-review/
├── README.md                      ← What this workflow does
├── WORKFLOW.md                    ← The executable prompt
├── SOP-weekly-review.md           ← Standard procedure
├── input-schema.json              ← What it expects
├── output-schema.json             ← What it produces
├── example-run-2026-05-20.md      ← Concrete example
└── integration/
    └── claude-project-config.json ← For persistent Claude Projects
```

### Layer 5: Templates (Reusable)
**Directory**: `TEMPLATES/`
- Agent bootstrap templates
- Protocol implementations (GUIDING, HONE, GAMES, etc.)
- Context pack loaders (Godheads & Myths)
- Rune definitions (token economy patterns)

### Layer 6: Archives (Historical)
**Directories**: `puff-archive/`, `dragteef-archive/`, `dt-automation/`
- Former repos consolidated here with full history
- Provides traceability
- Can be archived/deleted later if desired
- Git history preserved (initial import commit)

---

## Migration Strategy

### Phase 1: Create SEEDPOD Structure (Today)
1. Create new `SEEDPOD` repo (or rename existing)
2. Set visibility: **PUBLIC** (this is the entry point)
3. Add `.claude/` directory for Claude Code integration
4. Import CLAUDE.md (your SOP — Constitution)
5. Create README.md (public entry point)
6. Create DECK-OF-DRAGONS.md (bootstrap logic)

### Phase 2: Import Documentation (This week)
1. Move DRAGONSTEETH-Meta docs into `DRAGONSTEETH-META/`
2. Structure into: Concept, Phases, Protocols, Constitution, Artifacts, Reference, Evolution, Horizon
3. Create navigation index (MOC)
4. Verify all cross-links resolve

### Phase 3: Create Workflows (Ongoing)
1. **First workflow**: Your weekly project review (already designed)
2. Second workflow: HONE protocol session
3. Third workflow: GAMES session template
4. Fourth workflow: ODINSPEAR & ORO (protected layer)

### Phase 4: Import Micro-Repos (Weeks 2-3)
1. Import `puff/` as `puff-archive/`
   - Full git history preserved in initial commit
   - Annotate: "Merged into SEEDPOD as primary artifact experiment"
2. Import `dragteef/` as `dragteef-archive/`
   - Annotate: "Merged into SEEDPOD as variant naming exploration"
3. Import `dt/` as `dt-automation/`
   - Annotate: "Merged into SEEDPOD as PowerShell automation layer"

### Phase 5: Deprecate Old Repos (Week 4)
1. Update `puff`, `dragteef`, `dt` README:
   ```
   # ⚠️ ARCHIVED
   This repo has been consolidated into [SEEDPOD](https://github.com/metalfingers88/SEEDPOD)
   
   For the current, unified DRAGONSTEETH entry point, see SEEDPOD.
   ```
2. Archive them (GitHub archive feature) or make them private
3. Keep them accessible for history, but redirect users to SEEDPOD

---

## What Goes Where: File Placement Guide

### Into `CLAUDE.md` (Constitution layer)
- SOP — Constitution v1.0
- 10 ranked CDPs
- Meta-sections (versioning, adapters, vocabulary index)
- Governance rules (Destructive Synthesis Authority)

### Into `DECK-OF-DRAGONS.md` (Bootstrap layer)
- Boot sequence definition
- Signal order (which protocols fire first)
- ODINSPEAR & ORO reference
- Cold-start behavior (what happens if no prior state exists)

### Into `DRAGONSTEETH-META/`
- All concept notes (DRAGONSTEETH, RUNNELS, Larger Goals, The Two Es)
- Phase roadmap (Phase 1-4 definitions)
- All protocol documentation (GUIDING, HONE, GAMES, NDENT, etc.)
- Constitution docs (CDPs, SOP references)
- Artifacts (SEEDPOD, DECK, ODINSPEAR, Godheads & Myths, Heimdall & Bifrost)
- Reference (Glossary)
- Evolution (Timeline, session notes)
- Horizon (Open Threads)

### Into `WORKFLOWS/weekly-review/`
Your new weekly project breakdown automation:
- Prompt (GUIDING + GAMES protocol)
- SOP (how to run it)
- Input: projects list, past week's context
- Output: structured breakdown by The Two Es
- Trigger: every Monday 9 AM (once implemented)

### Into `TEMPLATES/`
- `ODINSPEAR.template.md` — Protected layer bootstrap
- `agent-bootstrap.md` — How to spin up new agent instances
- `godheads-loader.template.md` — Context packet loading
- `rune-definition.template.md` — Token economy patterns
- `protocol-instance.template.md` — How to run any protocol

### Into `puff-archive/`, etc.
- Full git history from original repos
- README explaining why it was consolidated
- Links back to SEEDPOD as the canonical source

---

## Public README for SEEDPOD

```markdown
# SEEDPOD

The **canonical entry point** for DRAGONSTEETH — a self-evolving, model-agnostic, 
platform-agnostic agentic orchestration framework.

> "Cadmus sows dragon's teeth → Spartoi spring up. 
> Here: SEEDPOD sows CDPs → capable agent-instances spring up."

## What This Is

SEEDPOD is the **first concrete workflow instance** of the DRAGONSTEETH framework.
It provides:

- **Constitution**: The SOP that governs all instances
- **Bootstrap**: The DECK OF DRAGONS loader mechanism
- **Workflows**: Deployable, self-refining procedures
- **Templates**: Reusable agent patterns
- **Documentation**: Complete framework reference (cold-start ready)

## Quick Start

1. Read [CLAUDE.md](./CLAUDE.md) — the constitution that governs everything
2. Understand [DECK-OF-DRAGONS.md](./DECK-OF-DRAGONS.md) — how the system boots
3. Pick a [workflow](./WORKFLOWS/) to deploy
4. Review [DRAGONSTEETH-META/](./DRAGONSTEETH-META/) for framework deep-dives

## Core Principles

Evaluated perpetually against **The Two Es**:
- **Efficiency** — token economy, no wasted work
- **Extensibility** — every artifact generalizes without rewrite

## Use Cases

- **Self-refining AI workflows** (your weekly project reviews)
- **Persistent multi-session Claude Projects**
- **Cross-platform consistency** (Claude.ai + Claude Code)
- **Model-agnostic agentic orchestration**
- **Knowledge system bootstrapping**

## Files at a Glance

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Constitution (always loaded first) |
| `DECK-OF-DRAGONS.md` | Bootstrap loader |
| `DRAGONSTEETH-META/` | Full framework documentation |
| `WORKFLOWS/` | Deployable workflow instances |
| `TEMPLATES/` | Reusable agent templates |
| `.claude/` | Claude Code configuration |

## Status

- **Phase**: 1 — ODINSPEAR/ORO Buildout (current frontier)
- **Stability**: Active development
- **Last Updated**: [date]
- **Visibility**: Public (entry point)

## Integration

- Use with **Claude.ai** or **Claude Code**
- Set up persistent **Claude Projects** for multi-session workflows
- Deploy **workflows** as scheduled triggers or manual runs
- Boot new **agent instances** that inherit the constitution

---

See [DRAGONSTEETH-META/00-Index/](./DRAGONSTEETH-META/00-Index/) for complete navigation.
```

---

## Technical Implementation Steps

### Step 1: Create SEEDPOD Repo Structure Locally
```bash
mkdir -p SEEDPOD/{DRAGONSTEETH-META,WORKFLOWS,TEMPLATES,.claude/{agents,hooks}}
cd SEEDPOD

# Create core files
touch CLAUDE.md
touch DECK-OF-DRAGONS.md
touch README.md
touch .gitignore

# Create directories
mkdir -p DRAGONSTEETH-META/{00-Concept,01-Phases,02-Protocols,03-Constitution,04-Artifacts,05-Reference,06-Evolution,07-Horizon}
mkdir -p WORKFLOWS/weekly-review
mkdir -p TEMPLATES
mkdir -p puff-archive dragteef-archive dt-automation
```

### Step 2: Populate Core Files
1. `CLAUDE.md` ← Import from vault's SOP — Constitution
2. `DECK-OF-DRAGONS.md` ← Design bootstrap sequence (documented below)
3. `README.md` ← Use template above
4. `.claude/settings.json` ← Claude Code config (documented below)

### Step 3: Import Documentation
1. Copy all DRAGONSTEETH-META files into their respective directories
2. Update all cross-links to work with new structure
3. Create MOC (Map of Content) navigation file

### Step 4: Create First Workflow
Build `WORKFLOWS/weekly-review/` with your project breakdown automation

### Step 5: Initialize & Push
```bash
git init
git add .
git commit -m "SEEDPOD v1.0: Consolidated DRAGONSTEETH entry point

- Constitution (CLAUDE.md): SOP v1.0 + 10 CDPs
- Bootstrap (DECK-OF-DRAGONS): Bootstrap loader mechanism
- Framework docs: Complete DRAGONSTEETH-META reference
- Workflows: weekly-review (project breakdown automation)
- Archives: puff, dragteef, dt consolidated with full history
- Evaluated against The Two Es (Efficiency & Extensibility)

Phase 1 frontier: ODINSPEAR/ORO protected layer + web integration"

git remote add origin https://github.com/metalfingers88/SEEDPOD
git push -u origin main
```

---

## DECK OF DRAGONS Bootstrap Sequence

This file defines what fires when a new SEEDPOD instance boots:

```markdown
# DECK OF DRAGONS — Bootstrap Loader

## Boot Sequence

1. **Load Constitution** (CLAUDE.md)
   - 10 ranked CDPs set the governing rules
   - Vocabulary index (Glossary) loaded for cold-start
   - Versioning metadata registered

2. **Verify Invariants** (The Two Es check)
   - Efficiency: no redundant passes, token economy
   - Extensibility: does this generalize to new workflows?
   - If violated → fire ODINSPEAR, await approval

3. **Initialize Protocols** (in order)
   - GUIDING (user-facing intake)
   - HONE (self-teaching synthesis)
   - GAMES (focused token refinement)
   - OILING (persistence)
   - NDENT (refinement pass)
   - RUNES (token patterns)
   - FEEDBACK-CAPTURE (learning loop)
   - PRODUCTIVE-DRIFT (controlled exploration)

4. **Load Context Packets** (Godheads & Myths)
   - Static templates first (fast path)
   - Dynamic learned ordering next (if available)
   - User can override via Attention Budget

5. **Activate Workflows** (based on trigger)
   - If scheduled: fire corresponding workflow (e.g., weekly-review)
   - If interactive: accept user prompt
   - If batch: consume input schema

6. **Run Debrief** (after any synthesis event)
   - Mandatory reflection even if "it was fine"
   - Output feeds HONE for next-iteration refinement

## Signals & Contingencies

- **No prior state**: Degrade gracefully, offer to author DECK
- **Constitution violated**: Fire ODINSPEAR, halt execution, await approval
- **Efficiency loss detected**: Log to NDENT, surface in debrief
- **Extensibility failure**: Mark for next phase review

## Runes (Token Economy Markers)

Each SEEDPOD instance carries these runes:
- 🐉 DRAGONSTEETH version ID
- 📜 Constitution version
- 🔒 ODINSPEAR seal (protected layer status)
- 🎲 DECK shuffle (bootstrap randomness, if applicable)
- ⚙️ Phase indicator (1-4)
```

---

## Claude Code Configuration

**.claude/settings.json**
```json
{
  "model": "claude-opus-4-8",
  "cwd": "/path/to/SEEDPOD",
  "hooks": {
    "on-session-start": "run .claude/hooks/bootstrap.sh",
    "on-session-stop": "run .claude/hooks/debrief.sh"
  },
  "permissions": {
    "allow": [
      "bash",
      "git",
      "read:CLAUDE.md",
      "read:DRAGONSTEETH-META/**",
      "read:WORKFLOWS/**",
      "write:WORKFLOWS/weekly-review/**"
    ]
  },
  "env": {
    "SEEDPOD_PHASE": "1",
    "DRAGONSTEETH_VERSION": "1.0",
    "CONSTITUTION_VERSION": "1.0"
  }
}
```

---

## Success Criteria

✅ SEEDPOD consolidation is complete when:

1. **Unified Entry Point**: SEEDPOD is THE canonical DRAGONSTEETH repo
2. **Public & Discoverable**: README + clear structure guides new instances
3. **Constitution Preserved**: CLAUDE.md immutable, versioned, always first
4. **Workflows Deployable**: First workflow (weekly-review) runs successfully
5. **History Intact**: puff, dragteef, dt archived with full git history
6. **Cold-Start Ready**: Glossary + templates allow bootstrapping from zero
7. **Scored by The Two Es**: Every module evaluated for efficiency & extensibility

---

## Timeline

- **Day 1**: Create repo structure + import CLAUDE.md + DECK-OF-DRAGONS
- **Days 2-3**: Import DRAGONSTEETH-META docs + fix links
- **Days 4-5**: Create weekly-review workflow + TEMPLATES
- **Days 6-7**: Import archives (puff, dragteef, dt) + test bootstrap
- **Week 2**: Deprecate old repos + public announcement

**Estimated Effort**: 4-7 days of focused consolidation work.

