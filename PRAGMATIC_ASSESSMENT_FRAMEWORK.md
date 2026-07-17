# Pragmatic Assessment Framework
## Reuse + Measure + Augment (Not Replace)

**Principle**: We already have sophisticated systems (DRAGONSTEETH, Obsidian Knowledge Seed). Don't rebuild. Assess what's working, fix what isn't, use cloud as augmentation layer.

---

## Part 1: What We Already Have (Inventory)

### ✅ DRAGONSTEETH Framework (ACTIVE)
**Status**: Fully designed, 32 docs, ready to deploy  
**What works**: 
- Constitutional design (CDPs ranked by irreversibility)
- Self-referential architecture (teaches what it does)
- Evaluation lens (The Two Es: Efficiency & Extensibility)
- Protocol definitions (GUIDING, HONE, GAMES, OILING, etc.)

**What's unclear**:
- Whether SEEDPOD actually boots (not tested)
- Which protocols matter most in practice
- How The Two Es scoring actually works in real sessions
- Whether tooth coordination or adversarial critique is better

### ✅ Obsidian Knowledge Seed (ACTIVE)
**Status**: Fully designed, 6 core documents  
**What works**:
- Context layering (8-layer model for token management)
- Molting principle (knowledge grows by subtraction)
- Prompt engineering workflow (Task → Context → References → Evaluate → Iterate)
- Provenance tracking (source + rights + access + date + version + reviewer)

**What's unclear**:
- Whether local LLM workflow actually improves over pure cloud
- Optimal granularity for "atomic notes"
- Whether embeddings strategy works in practice
- How much context is "too much"

### ✅ Three Micro-Repos (EXPERIMENTAL)
**Status**: Active but scattered (puff, dragteef, dt)  
**What works**:
- Naming metaphor resonates (dragon's teeth, magic dragon)
- Can spin up experiments quickly

**What's unclear**:
- Are these serving a purpose, or just clutter?
- Should they be consolidated or kept separate?
- Do they demonstrate DRAGONSTEETH, or confuse it?

### ✅ Weekly Project Breakdown Goal
**Status**: Designed but not deployed  
**What works**:
- You want weekly reviews of unbroadcast projects
- You have 11 repos needing this structure
- You have automated scheduling capability

**What's unclear**:
- What format/depth is actually useful?
- How often is "weekly" the right cadence?
- What metric indicates "ready to broadcast"?

---

## Part 2: Honest Assessment Questions

**Before implementing SEEDPOD consolidation, ask:**

1. **Constitutional Layer**
   - Q: Do the 10 CDPs actually govern decisions, or are they intellectual scaffolding?
   - Measure: Log decisions made in next 3 workflows. Count how many reference a specific CDP.
   - Expected: If CDPs don't show up in real decisions, they're decorative.

2. **Efficiency & Extensibility Scoring**
   - Q: Can we actually score something as "wins efficiency, loses extensibility"?
   - Measure: Take 3 proposed changes. Score them. See if scoring matches intuition.
   - Expected: Scoring should catch real trade-offs, not be arbitrary.

3. **Protocol Utility**
   - Q: Which of (GUIDING, HONE, GAMES, OILING, NDENT) actually matter?
   - Measure: In your weekly reviews, which protocol would have helped most?
   - Expected: Rank them by impact. Drop low-impact ones from SEEDPOD v1.

4. **Molting Frequency**
   - Q: How often should knowledge systems evolve?
   - Measure: Track what changes between weekly reviews. Categorize changes.
   - Expected: Molting schedule should match change frequency.

5. **Context Pack Effectiveness**
   - Q: Is the 8-layer context model actually better than "throw everything at the prompt"?
   - Measure: Test: identical task, 8-layer vs. blob. Compare token efficiency + quality.
   - Expected: If 8-layer doesn't beat blob by 20%+ efficiency, reconsider.

---

## Part 3: Reuse Strategy (Build on What Works)

### DON'T Rebuild
- ❌ Don't redesign the CDPs (they're good)
- ❌ Don't reinvent protocols (they're thoughtful)
- ❌ Don't rewrite the epistemology (Obsidian Seed is sound)

### DO Reuse
- ✅ **Keep CLAUDE.md as-is** — import it into SEEDPOD without changes
- ✅ **Import all 32 DRAGONSTEETH docs** — as reference, not redocumentation
- ✅ **Reuse protocol names** — but implement only what you'll actually use
- ✅ **Adopt The Two Es scoring** — test it on real decisions

### DO Simplify for First Run
- ✅ **SEEDPOD v1.0** should be minimal-viable
  - Constitution (CDPs)
  - One bootstrap protocol (DECK OF DRAGONS)
  - Two active protocols (GUIDING + HONE)
  - One workflow (weekly review)
  - Templates for future expansion

- ✅ **Leave room for growth**
  - Not "complete DRAGONSTEETH"
  - But "foundation that doesn't need rebuilding"

---

## Part 4: Cloud as Augmentation Layer

### What Cloud Does WELL
1. **Persistent State** — SEEDPOD instance continues across sessions
2. **Automation Triggers** — Weekly review runs without manual intervention
3. **Cross-Device Continuity** — Start on desktop, resume on phone/cloud
4. **Historical Tracking** — Every weekly review stored + searchable
5. **Template Library** — Archive of all workflows ever run

### What Cloud Does POORLY
1. **Real-time Interaction** — Local LLM is faster for iterative refinement
2. **Privacy/Sensitivity** — Some thinking should stay local
3. **Cost at Scale** — Lots of small workflows = expensive
4. **Reproducibility** — Cloud models change; local models are stable

### Recommended Hybrid Strategy
```
LOCAL (Your Desktop, When It's Running)
├─ Real-time iteration on ideas
├─ Sensitive/private thinking
├─ Cheap experimentation
└─ Quick feedback loops

         ↓ (SEEDPOD acts as bridge)

CLOUD (Persistent, Automated, Resumable)
├─ Weekly automation (runs without you)
├─ Project tracking (central repository)
├─ Public workflows (FractileRotEEZ, etc.)
└─ Long-term history (archives)
```

**Example Flow**:
1. Local: Iterate on a new protocol (cheap, fast)
2. Hybrid: Test it in SEEDPOD (cloud-backed)
3. Cloud: Archive results + track effectiveness
4. Local: Refine based on data
5. Cloud: Deploy as permanent workflow

---

## Part 5: Measurement Framework

**After first month of using SEEDPOD, measure:**

### Constitution Health
```
📊 Metric: "CDP Decision Coverage"
   How many real decisions reference at least one CDP?
   
   Target: >60% of decisions reference a CDP
   Baseline: Unknown (first month will establish)
   
   If <30%: CDPs are decorative, redesign
   If 30-60%: Good foundation, keep going
   If >60%: Constitution is guiding real work, refine + expand
```

### Protocol Effectiveness
```
📊 Metric: "Protocol Utility per Session"
   For each protocol, track: "Did I need this session?"
   
   GUIDING:       [ ] [ ] [ ] [ ] [ ]  (week 1-5)
   HONE:          [ ] [ ] [ ] [ ] [ ]
   GAMES:         [ ] [ ] [ ] [ ] [ ]
   OILING:        [ ] [ ] [ ] [ ] [ ]
   NDENT:         [ ] [ ] [ ] [ ] [ ]
   
   Target: Each protocol used 3+ times/month
   If unused: Remove from SEEDPOD, archive for later
```

### Efficiency Gains
```
📊 Metric: "Token Economy Improvement"
   Measure: Tokens spent / Value generated
   
   Baseline: Cloud model default prompting
   Test: Same task with 8-layer context packing
   
   Formula: Value = (Quality Score × 5) - Tokens Spent
   
   Target: 8-layer > baseline by >20%
   If not: Simplify context strategy
```

### Extensibility Check
```
📊 Metric: "Can someone else run this?"
   
   Test: Give SEEDPOD to someone else (or pretend you're new to it)
   Can they:
   - [ ] Understand the constitution in 10 minutes?
   - [ ] Boot a new instance without help?
   - [ ] Add a workflow without rewriting the core?
   - [ ] Modify a protocol without breaking others?
   
   If <3/4: Fix documentation or redesign
   If 4/4: Good extensibility, keep pattern
```

### Weekly Breakdown Utility
```
📊 Metric: "Action Count"
   After each weekly review, count:
   - Items clarified (not actionable before, clear after)
   - Blockers identified (blocking progress)
   - Decisions made (projects to ship vs. archive)
   
   Target: >3 actionable insights per review
   If <1: Review format is busy-work, redesign
```

---

## Part 6: First Month Agenda (Reuse-Focused)

### Week 1: Import + Assess
- [ ] Import CLAUDE.md (no changes)
- [ ] Import DRAGONSTEETH-META (reference only)
- [ ] Set up SEEDPOD structure
- [ ] Run first weekly review
  - **Measure**: Could you score it against CDPs? Against The Two Es?
  - **Result**: Document which CDPs were relevant

### Week 2: Simplify
- [ ] Identify which 2-3 protocols you'll use (not all 9)
- [ ] Deactivate the rest
- [ ] Update docs to reflect v1.0 scope
  - **Measure**: Did cutting protocols change utility? By how much?

### Week 3: Test Effectiveness
- [ ] Run 3 workflows (2 weekly reviews + 1 custom)
- [ ] Score each against The Two Es
- [ ] Log which decisions reference CDPs
- [ ] Measure token efficiency (if possible)

### Week 4: Evaluate
- [ ] Complete honesty: Is SEEDPOD working?
- [ ] Review metrics (from Part 5)
- [ ] List what's good, what's waste
- [ ] Decide: Keep current structure, or pivot?

**Decision at Week 4**:
- ✅ "This is valuable, expand to weekly automation" → Go full SEEDPOD
- 🟡 "This works but needs tweaks" → Iterate on v1.0
- ❌ "This isn't working" → Keep frameworks, but change deployment

---

## Part 7: What NOT to Do

### ❌ Don't Over-Engineer
- Don't try to implement all 4 phases of DRAGONSTEETH at once
- Don't try to run all 9 protocols in week 1
- Don't try to perfect The Two Es scoring before using it

### ❌ Don't Lose Pragmatism
- Don't keep systems that don't measurably help
- Don't preserve complexity for "future extensibility" that never happens
- Don't run automated workflows that you don't review

### ❌ Don't Displace Local Work
- Cloud should augment, not replace, local iteration
- Don't move all thinking to cloud (private > public by default)
- Don't assume cloud version is better just because it's persistent

### ❌ Don't Ignore Signals
- If a protocol shows zero utility after 2 weeks, cut it
- If CDPs never appear in real decisions, redesign them
- If weekly reviews feel useless, change the format immediately

---

## Part 8: Success Definition

**SEEDPOD is successful when:**

1. ✅ You can boot a new instance from CLAUDE.md + DECK OF DRAGONS in <15 min
2. ✅ Weekly automation runs without breaking
3. ✅ >60% of decisions reference at least one CDP
4. ✅ Metrics show 8-layer context is better than blob approach
5. ✅ Someone could understand it from the docs (extensibility works)
6. ✅ You prefer using it over unstructured prompting
7. ✅ It takes <2 hours/week to maintain

**If all 7 are true at week 4**: Full deployment. Consolidate repos. Run forever.

**If 4-6 are true**: Good foundation. Keep going. Iterate.

**If <4 are true**: Stop. Preserve frameworks. Try a different deployment strategy.

---

## Summary: The Honest Question

> "After a month of using SEEDPOD, will I prefer it to just writing prompts?"

If the answer is **yes**, it's working. Keep it.

If the answer is **no**, it's overhead. Archive it.

The goal isn't to prove the framework is brilliant. The goal is to prove it's **useful to you, right now, in practice**.

Measure that. Act on it. Adjust.

