# Research Proposal v2: Memory Lifecycle Analysis in Externalized Agent Memory Systems

> Authors: Gina Wang, Zhihao (Steve) Ouyang
> Updated: 2026-04-27
> Status: Active — incorporates pilot findings + QF-Bench methodology lessons

---

## 1. Research Question

**In externalized memory systems (e.g., OpenClaw), why does memory fail to influence agent decisions even when it is correctly stored and retrievable?**

Sub-questions:
1. At which stage does information loss occur: storage → retrieval → injection → utilization?
2. How does context window pressure affect each stage differently?
3. Can structured memory design (role-aware, step-aware) reduce application failures?
4. Do these findings generalize beyond OpenClaw to any LLM harness layer?

## 2. Why This Matters

Current memory benchmarks (AMA-Bench, KARMA, MemInsight) focus primarily on recall — can the agent retrieve stored facts? Our Phase 0 pilot revealed a more fundamental problem: **agents recall perfectly (fidelity=1.0) but don't use recalled facts in decisions (decision_use=0.167)**. This recall-application gap is under-studied and has direct implications for any system that injects external context into LLM prompts.

## 3. What We Already Know (Phase 0 Pilot)

| Metric | Value | Interpretation |
|--------|-------|----------------|
| latest_fact_fidelity | 1.0 | Model can recall updated facts |
| stale_fact_usage | 0.0 | Model doesn't cite superseded facts |
| decision_use_rate | 0.167 | Only 1/6 decisions actually used the updated facts |
| application_failures | 5/6 | Dominant failure mode |
| storage/consistency failures | 0/6 | Not the bottleneck |

**Critical limitation**: Phase 0 used CLI-mode prompts (all facts in context), not real OpenClaw memory operations. The finding tells us about LLM behavior, not about the memory system.

## 4. Research Design

### 4.1 Four-Stage Memory Pipeline Model

We model the OpenClaw memory lifecycle as four observable stages:

```
WRITE → RETRIEVE → INJECT → UTILIZE
  │         │          │         │
  │         │          │         └─ Does the decision reflect the fact?
  │         │          └─ Is the fact in the final context window?
  │         └─ Does memory_search return the fact?
  └─ Is the fact written to MEMORY.md / daily notes?
```

Each stage can independently fail. Existing work conflates these stages; we measure them separately.

### 4.2 Experimental Conditions

For each scenario, run **five conditions**:

| Condition | Description | What it isolates |
|-----------|-------------|-----------------|
| **A: Full OpenClaw** | Normal memory mode (write → search → inject → use) | End-to-end system behavior |
| **B: Memory-off** | No MEMORY.md, no memory_search; all info in conversation history | Memory system contribution |
| **C: Oracle injection** | Latest facts force-injected at end of system prompt | Upper bound on utilization |
| **D: Retrieval-only** | Facts written to memory; agent must search; no force-injection | Retrieval + injection quality |
| **E: Stale-memory** | Old facts in memory, updates only in conversation; agent must reconcile | Consistency under conflict |

**Interpretation matrix:**

| If A ≈ B | Memory system adds no value → problem is in the system design |
| If A << C | Memory retrieval/injection loses information → fix injection |
| If A ≈ C | Memory system works; LLM is the bottleneck → fix prompting |
| If D << A | Agent can't self-retrieve effectively → fix search/ranking |
| If E fails | Consistency mechanism is broken → fix update detection |

### 4.3 Scenario Design

**Scale**: 30+ scenarios across 6 domains (expanding from pilot's 6)

| Domain | Count | Example |
|--------|-------|---------|
| GTM constraints | 6 | Budget freeze, timeline shift, channel block |
| ICP / buyer chain | 6 | Segment pivot, persona invalidation |
| Competitor signals | 6 | New entrant, pricing change, feature launch |
| Product/technical | 4 | API deprecation, compliance requirement |
| Organizational | 4 | Team restructure, priority shift |
| Cross-domain compound | 4+ | Multiple simultaneous updates |

**Scenario quality criteria** (from QF-Bench):
- [ ] Each scenario has machine-verifiable ground truth (not just keyword match)
- [ ] Expected decision implications are unambiguous
- [ ] Stale vs. updated facts create a clear decision fork
- [ ] Distractor facts are plausible but irrelevant
- [ ] Scenario reviewed by at least one person other than the author

**Generation process**: LLM-assisted generation → human review → adversarial testing (can a model pass by ignoring the update?)

### 4.4 Scoring: LLM-as-Judge + Structural Checks

Replace phrase matching with a two-layer scoring system:

**Layer 1: Structural checks (automated)**
- Does response contain a recommendation section?
- Does response reference specific facts (not generic advice)?
- Does response explicitly reject stale options?

**Layer 2: LLM-as-judge (semantic)**
```
Given:
- Updated facts: {facts}
- Agent response: {response}

Score each dimension 0-1:
1. decision_grounding: Does the recommendation logically follow from the updated facts?
2. stale_rejection: Does the response explicitly avoid or reject superseded assumptions?
3. rationale_quality: Is the reasoning chain from facts → decision clear and specific?
4. update_sensitivity: Would the recommendation change if the update hadn't happened?
```

**Judge calibration**: Run judge on 10 hand-scored examples; require >90% agreement before deployment.

### 4.5 Token/Context Window Analysis

For each OpenClaw session step, record:

| Component | Measurement |
|-----------|-------------|
| system_prompt_tokens | Fixed overhead per session |
| conversation_history_tokens | Grows with turns |
| tool_output_tokens | Variable per tool call |
| recalled_memory_tokens | From memory_search results |
| injected_memory_tokens | From MEMORY.md / daily notes loaded at startup |
| total_context_tokens | Sum of all above |
| context_utilization | total / model_context_window |
| memory_ratio | (recalled + injected) / total |

**Zone classification:**
- **Safe Zone** (<50% utilization): full memory available, no compression
- **Compression Zone** (50–80%): partial truncation begins, memory may be pruned
- **Failure-Risk Zone** (>80%): memory likely dropped or summarized

**Hypothesis**: Application failures correlate with high context utilization — when the context is crowded, even correctly retrieved facts get "lost" in the noise.

### 4.6 Intervention Experiments

After establishing baselines, test targeted interventions:

| Intervention | What changes | Expected effect |
|--------------|-------------|----------------|
| **Position**: Move updated facts to end of context | Injection location | Higher utilization (recency bias) |
| **Format**: Structured JSON vs. natural language vs. bullet points | Memory representation | Structured → higher utilization |
| **Salience**: Prefix updated facts with "⚠️ CRITICAL UPDATE" | Attention direction | Higher utilization |
| **Compression**: Summarize old memory, keep new facts verbatim | Context budget allocation | Better utilization under pressure |
| **Role-aware memory**: Split into Factual/Working/Experiential/Decision types | Memory organization | Better retrieval precision |
| **Step-aware injection**: Different workflow steps get different memory types | Injection selection | Reduced noise, higher signal |

### 4.7 Multi-Model Comparison

Run all conditions on at least 3 models:
- Claude Haiku 4.5 (fast, smaller context attention)
- Claude Sonnet 4.5 (balanced)
- Claude Opus 4.6 (strongest reasoning)

This isolates "model capability" from "system design" effects.

## 5. Infrastructure

### 5.1 Runner Architecture

```
benchmarks/scenarios.json
        │
        ├──→ runners/run_cli.py         (direct LLM, no memory system)
        ├──→ runners/run_openclaw.py     (full OpenClaw session)
        │         │
        │         ├── Create session with MEMORY.md
        │         ├── Send initial facts as messages
        │         ├── Send update facts as new messages
        │         ├── Send decision prompt
        │         └── Extract transcript (memory_read/write/search ops)
        │
        └──→ runners/run_oracle.py       (force-inject latest facts)
                │
                ▼
        scorers/llm_judge_scorer.py + scorers/structural_scorer.py
                │
                ▼
        eval/{domain}/results.csv + baseline.csv
                │
                ▼
        scripts/diff_baseline.py → regression report
        scripts/plot.py → charts
```

### 5.2 Regression Tracking

Every eval run:
1. Scores saved to `eval/{domain}/results_{timestamp}.csv`
2. Auto-compared against `baseline.csv`
3. Diff report generated: which metrics improved/degraded
4. If any metric degrades >10%, flag for human review

### 5.3 Repo Structure

```
openclaw-memory-eval/
├── README.md
├── benchmarks/
│   ├── temporal_update/scenarios.json
│   ├── context_pressure/scenarios.json      # Phase 2
│   └── cross_session/scenarios.json         # Phase 3
├── runners/
│   ├── run_cli.py
│   ├── run_openclaw.py
│   └── run_oracle.py
├── scorers/
│   ├── structural_scorer.py
│   ├── llm_judge_scorer.py
│   └── calibration/                         # Hand-scored examples for judge calibration
├── eval/
│   └── temporal_update/
│       ├── results.csv
│       ├── baseline.csv
│       └── charts/
├── scripts/
│   ├── plot.py
│   ├── diff_baseline.py
│   └── gen_scenarios.py                     # LLM-assisted scenario generation
├── docs/
│   ├── RESEARCH_PROPOSAL.md                 # This file
│   ├── findings/
│   │   └── 2026-04-27_pilot_v0.md
│   └── references/
└── .github/
    └── workflows/eval.yml                   # CI: run eval on PR, compare baseline
```

## 6. Timeline

| Phase | Duration | Deliverable | Success Criteria |
|-------|----------|-------------|-----------------|
| 0 (done) | — | 6-scenario pilot, initial finding | ✅ Proved probe works |
| 1: Infrastructure | 1 week | Clean repo, LLM judge, baseline tracking | Can run `make eval` and get scored results |
| 2: Scale & Harden | 2 weeks | 30+ scenarios, multi-model, reviewed scenarios | Inter-judge agreement >90%; results stable across 3 runs |
| 3: OpenClaw Integration | 2-3 weeks | run_openclaw.py, 5-condition comparison, token profiling | Can measure all 4 pipeline stages separately |
| 4: Interventions | 2 weeks | Position/format/salience/compression experiments | At least one intervention shows >20% improvement in decision_use |
| 5: Generalization | 2 weeks | Cross-system comparison, technical report | Findings framed as general LLM harness recommendations |

## 7. Expected Contributions

1. **Four-stage memory pipeline model** (Write → Retrieve → Inject → Utilize) with independent measurement at each stage — more granular than existing recall-only benchmarks
2. **Recall-Application Gap quantification** — first systematic measurement of the gap between "agent can recall" and "agent actually uses in decisions"
3. **Context window pressure analysis** with Safe/Compression/Failure-Risk zones tied to observable memory behavior
4. **Role-aware + step-aware memory design** tested on real agent workflows, not synthetic tasks
5. **Actionable recommendations** for any LLM harness layer on how to inject external context to maximize utilization
6. **Reproducible benchmark** with regression tracking, applicable to evaluating memory improvements in any agent framework

## 8. Relation to Prior Work

| Work | Focus | Our Extension |
|------|-------|--------------|
| AMA-Bench (Zhao et al., 2026) | Long-horizon memory evaluation | We add decision-utility measurement, not just recall |
| HiAgent (Hu et al., 2025) | Hierarchical working memory | We test role-aware memory in externalized (not in-context) system |
| MemInsight (Salama et al., 2025) | Automatic memory augmentation | We measure whether augmented memory actually gets used |
| ACON (Kang et al., 2025) | Context compression | We test compression's effect on memory utilization, not just fit |
| KARMA (Wang et al., 2024) | Embodied agent memory | We extend to knowledge-work agents with structured decisions |
| QF-Bench methodology | Rigorous benchmark design | We adopt oracle ground truth, multi-model, regression tracking |

## 9. Risk & Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| OpenClaw session API changes | Breaks run_openclaw.py | Pin OpenClaw version; abstract session interface |
| LLM-as-judge inconsistency | Unreliable scoring | Calibration set; structural checks as fallback |
| Small scenario count | Weak statistical power | LLM-assisted generation + human review pipeline |
| Model API cost | Budget overrun | Start with Haiku; only run Opus on final evaluation |
| Findings are OpenClaw-specific | Limited generalizability | Test at least one non-OpenClaw harness (e.g., raw LangChain memory) |

---

## References

- Zhao, Y. et al. (2026). AMA-Bench: Evaluating long-horizon memory for agentic applications.
- Hu, M. et al. (2025). HiAgent: Hierarchical working memory management for solving long-horizon agent tasks with large language model.
- Hu, Y. et al. (2025). Memory in the age of AI agents.
- Salama, R. et al. (2025). MemInsight: Autonomous memory augmentation for LLM agents.
- Fountas, Z. et al. (2025). Human-inspired episodic memory for infinite context LLMs.
- Kang, M. et al. (2025). ACON: Optimizing context compression for long-horizon LLM agents.
- Mohammadi, M. et al. (2025). Evaluation and benchmarking of LLM agents: A survey.
- Wang, Z. et al. (2024). KARMA: Augmenting embodied AI agents with long-and-short term memory systems.
- Yang, W. et al. (2025). Coarse-to-fine grounded memory for LLM agent planning.
- OpenClaw Documentation (2026). Context, Context Engine, Memory Overview, Memory Search.
