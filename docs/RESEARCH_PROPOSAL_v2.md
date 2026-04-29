# Research Proposal v2: Memory Lifecycle Analysis in Externalized Agent Memory Systems

> Authors: Gina Wang, Zhihao (Steve) Ouyang
> Updated: 2026-04-29
> Status: Active — incorporates pilot findings + QF-Bench methodology + infrastructure design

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

**Gap between pilot and real OpenClaw**: Pilot data is a single JSON with prompt_text + raw_response (one-shot QA). Real OpenClaw sessions are JSONL streams with user → assistant (thinking + tool calls) → toolResult → ... across N turns with memory_search/memory_get operations. The pilot completely skips the retrieval → injection layer, which is where information loss most likely occurs.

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

| Result Pattern | Diagnosis | Action |
|---------------|-----------|--------|
| A ≈ B | Memory system adds no value | Redesign memory system |
| A << C | Retrieval/injection loses information | Fix injection pipeline |
| A ≈ C | Memory system works; LLM is the bottleneck | Fix prompting/model |
| D << A | Agent can't self-retrieve effectively | Fix search/ranking |
| E fails | Consistency mechanism is broken | Fix update detection |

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

## 5. Infrastructure: Reproducible Testing Environment

### 5.1 Design Principles

Two competing needs:
1. **Reproducibility** — pinned versions, isolated environment, deterministic setup
2. **Realism** — testing real OpenClaw memory behavior, not a mock

Solution: **Docker locks the environment; Session Snapshots lock the state.**

### 5.2 Docker Image

```dockerfile
FROM node:24-slim

# Pin OpenClaw version for reproducibility
RUN npm install -g openclaw@x.y.z

# Minimal config: model API key only, no Telegram/Signal/etc.
COPY openclaw-test.json /root/.openclaw/openclaw.json

# Test runner + scoring
COPY runner/ /runner/
COPY scorers/ /scorers/

WORKDIR /workspace
COPY entrypoint.sh /entrypoint.sh
ENTRYPOINT ["/entrypoint.sh"]
```

**Image size estimate**: ~500MB (Node.js 300MB + OpenClaw ~200MB). No GPU needed.

### 5.3 Session Snapshots

The key insight: **OpenClaw memory is just files** (MEMORY.md, memory/*.md). Snapshots are cheap.

We need 4 snapshot types to test different conversation states:

```
snapshots/
├── fresh/                          # Empty session — test memory from scratch
│   └── workspace/
│       ├── AGENTS.md               # Minimal agent config
│       └── SOUL.md
│
├── mid_conversation_10turns/       # 10 turns in — memory has some content
│   ├── workspace/
│   │   ├── MEMORY.md               # 5 stored facts
│   │   ├── memory/2026-04-15.md    # Daily notes
│   │   └── AGENTS.md
│   └── session.jsonl               # 10-turn conversation history
│
├── heavy_context_80pct/            # Near context limit — compression zone
│   ├── workspace/
│   │   ├── MEMORY.md               # 20+ stored facts
│   │   └── memory/*.md             # Multiple days of notes
│   └── session.jsonl               # 50+ turn conversation
│
└── cross_session/                  # Simulates "next day" — new session, old memory
    ├── workspace/
    │   ├── MEMORY.md               # Rich memory from prior sessions
    │   └── memory/*.md
    └── (no session.jsonl — fresh session reads from files only)
```

**Snapshot size**: ~1-5MB each (text files only).

### 5.4 Test Execution Flow

```bash
#!/bin/bash
# entrypoint.sh — runs inside Docker container

# 1. Restore snapshot
cp -r /snapshots/$SNAPSHOT_NAME/* /workspace/

# 2. Start OpenClaw gateway (headless, no external channels)
openclaw gateway start --headless &
sleep 3

# 3. Run scenario
python3 /runner/run_scenario.py \
  --scenario /benchmarks/$SCENARIO_FILE \
  --condition $CONDITION \       # A/B/C/D/E
  --model $MODEL \               # haiku/sonnet/opus
  --output /output/

# 4. Export session transcript for analysis
cp /root/.openclaw/agents/*/sessions/*.jsonl /output/

# 5. Score results
python3 /scorers/score.py \
  --results /output/ \
  --output /output/scores.json
```

Each run:
1. Docker container starts → copies snapshot → starts OpenClaw
2. Runner sends scenario messages to OpenClaw session
3. Collects full transcript (including all memory_search/memory_get calls)
4. Scores results
5. Container destroyed (clean slate for next run)

### 5.5 Disk & Cost Estimates

```
Docker image:           ~500MB  (shared across all runs)
Per snapshot:           ~1-5MB  (text files)
Per run output:         ~50KB   (transcript + scores)

Full eval (30 scenarios × 5 conditions × 4 snapshots × 3 models):
  = 1,800 runs
  Output: ~90MB
  API cost: ~1,800 × $0.01-0.10 = $18-180 (model dependent)

Total disk: < 1GB
```

### 5.6 Generalization: MemoryInterface Abstraction

To test beyond OpenClaw, we abstract the memory system into a standard interface:

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass

@dataclass
class MemoryItem:
    content: str
    metadata: dict      # timestamp, source, type
    score: float        # retrieval relevance score

class MemoryInterface(ABC):
    """Any agent framework's memory reduces to these 4 operations."""

    @abstractmethod
    def write(self, key: str, content: str, metadata: dict) -> None:
        """Store a fact to persistent memory."""

    @abstractmethod
    def search(self, query: str, top_k: int = 5) -> list[MemoryItem]:
        """Retrieve relevant memories by semantic search."""

    @abstractmethod
    def get_context(self) -> str:
        """Return what actually enters the LLM context window."""

    @abstractmethod
    def get_decision(self, prompt: str) -> str:
        """Send a decision prompt and return the agent's output."""
```

**Adapters for each framework:**

```
MemoryInterface
├── OpenClawAdapter       # MEMORY.md + memory_search + session transcripts
│   └── Runs inside Docker with pinned OpenClaw version
├── LangChainAdapter      # ConversationBufferMemory / VectorStoreMemory
│   └── Direct Python API calls
├── ClaudeCodeAdapter     # CLAUDE.md + session memory
│   └── Via Codex CLI
├── AutoGenAdapter        # Teachable agent memory
│   └── Via AutoGen Python API
└── RawLLMAdapter         # No memory system (baseline control)
    └── Direct API call with all facts in prompt
```

**Benefits:**
1. Scenarios written once, shared across all frameworks
2. Scoring written once, shared across all frameworks
3. Direct cross-framework comparison: "OpenClaw memory vs. LangChain memory vs. no memory"
4. Adding a new framework = writing one adapter file

### 5.7 Runner Architecture (Complete)

```
benchmarks/
├── temporal_update/scenarios.json
├── context_pressure/scenarios.json
└── cross_session/scenarios.json
        │
        ├──→ adapters/openclaw_adapter.py    (Docker + real OpenClaw)
        ├──→ adapters/langchain_adapter.py   (direct Python)
        ├──→ adapters/raw_llm_adapter.py     (baseline, no memory)
        │
        ▼
    scorers/
    ├── structural_scorer.py    (automated checks)
    └── llm_judge_scorer.py     (semantic scoring)
        │
        ▼
    eval/{framework}/{domain}/
    ├── results_{timestamp}.csv
    ├── baseline.csv
    └── charts/
        │
        ▼
    scripts/
    ├── diff_baseline.py  → regression report
    ├── compare_frameworks.py → cross-framework analysis
    └── plot.py → visualization
```

### 5.8 Repo Structure

```
openclaw-memory-eval/
├── README.md
├── Dockerfile
├── docker-compose.yml
├── Makefile                         # make build, make eval, make compare
├── openclaw-test.json               # Minimal OpenClaw config for testing
├── entrypoint.sh
│
├── benchmarks/
│   ├── temporal_update/scenarios.json
│   ├── context_pressure/scenarios.json
│   └── cross_session/scenarios.json
│
├── snapshots/
│   ├── fresh/workspace/
│   ├── mid_conversation_10turns/
│   ├── heavy_context_80pct/
│   └── cross_session/
│
├── adapters/
│   ├── base.py                      # MemoryInterface ABC
│   ├── openclaw_adapter.py
│   ├── langchain_adapter.py
│   ├── claude_code_adapter.py
│   └── raw_llm_adapter.py
│
├── runners/
│   ├── run_scenario.py              # Main entry point
│   ├── run_batch.py                 # Batch all scenarios × conditions × models
│   └── run_single.py               # Debug: run one scenario interactively
│
├── scorers/
│   ├── structural_scorer.py
│   ├── llm_judge_scorer.py
│   └── calibration/                 # Hand-scored examples for judge validation
│       └── calibration_set.json
│
├── eval/                            # Generated outputs (gitignored except baselines)
│   ├── openclaw/temporal_update/
│   │   ├── results.csv
│   │   ├── baseline.csv
│   │   └── charts/
│   └── langchain/temporal_update/
│
├── scripts/
│   ├── plot.py
│   ├── diff_baseline.py
│   ├── compare_frameworks.py
│   └── gen_scenarios.py             # LLM-assisted scenario generation
│
├── docs/
│   ├── RESEARCH_PROPOSAL.md         # This document
│   ├── INFRASTRUCTURE.md            # Detailed setup & Docker guide
│   ├── findings/
│   │   └── 2026-04-27_pilot_v0.md
│   └── references/
│
└── .github/
    └── workflows/
        ├── eval.yml                 # CI: run eval on PR, compare baseline
        └── build.yml                # CI: build & test Docker image
```

## 6. Timeline

| Phase | Duration | Deliverable | Success Criteria |
|-------|----------|-------------|-----------------|
| 0 (done) | — | 6-scenario pilot, initial finding | ✅ Proved probe works |
| 1: Infrastructure | 1 week | Docker image, snapshots, Makefile, LLM judge | `make eval` produces scored results |
| 2: Scale & Harden | 2 weeks | 30+ scenarios, multi-model, reviewed scenarios | Inter-judge agreement >90%; results stable across 3 runs |
| 3: OpenClaw Integration | 2-3 weeks | OpenClaw adapter + Docker, 5-condition comparison, token profiling | Can measure all 4 pipeline stages separately |
| 4: Interventions | 2 weeks | Position/format/salience/compression experiments | ≥1 intervention shows >20% improvement in decision_use |
| 5: Generalization | 2 weeks | LangChain + Raw LLM adapters, cross-framework report | Cross-framework comparison with statistical significance |

## 7. Expected Contributions

1. **Four-stage memory pipeline model** (Write → Retrieve → Inject → Utilize) with independent measurement at each stage — more granular than existing recall-only benchmarks
2. **Recall-Application Gap quantification** — first systematic measurement of the gap between "agent can recall" and "agent actually uses in decisions"
3. **Context window pressure analysis** with Safe/Compression/Failure-Risk zones tied to observable memory behavior
4. **Reproducible Docker-based evaluation framework** with session snapshots, applicable to any externalized memory system
5. **MemoryInterface abstraction** enabling cross-framework comparison (OpenClaw vs. LangChain vs. Claude Code vs. baseline)
6. **Role-aware + step-aware memory design** tested on real agent workflows, not synthetic tasks
7. **Actionable recommendations** for any LLM harness layer on how to inject external context to maximize utilization

## 8. Relation to Prior Work

| Work | Focus | Our Extension |
|------|-------|--------------|
| AMA-Bench (Zhao et al., 2026) | Long-horizon memory evaluation | We add decision-utility measurement, not just recall |
| HiAgent (Hu et al., 2025) | Hierarchical working memory | We test role-aware memory in externalized (not in-context) system |
| MemInsight (Salama et al., 2025) | Automatic memory augmentation | We measure whether augmented memory actually gets used |
| ACON (Kang et al., 2025) | Context compression | We test compression's effect on memory utilization, not just fit |
| KARMA (Wang et al., 2024) | Embodied agent memory | We extend to knowledge-work agents with structured decisions |
| QF-Bench methodology | Rigorous benchmark design | We adopt oracle ground truth, multi-model, Docker isolation, regression tracking |

## 9. Risk & Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| OpenClaw API changes between versions | Breaks adapter | Pin version in Docker; version matrix testing |
| LLM-as-judge inconsistency | Unreliable scoring | Calibration set; structural checks as fallback; multi-judge consensus |
| Small scenario count | Weak statistical power | LLM-assisted generation + human review pipeline |
| Model API cost at scale | Budget overrun | Start with Haiku; only run Opus on final evaluation |
| Findings are OpenClaw-specific | Limited generalizability | MemoryInterface + ≥2 framework adapters |
| Docker container startup overhead | Slow iteration | Pre-built image cached; only rebuild on OpenClaw version change |
| Snapshot state doesn't match real usage | Ecological validity concern | Generate snapshots from real recorded sessions, not synthetic data |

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
