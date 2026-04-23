# Multi-Agent Research System (homework-lesson-10)

Extends hw8 with automated DeepEval testing: component-level evals for each agent, tool correctness checks, and end-to-end evaluation on a golden dataset.

## Architecture

```
User (REPL)
  │
  ▼
Supervisor Agent
  ├── plan(request)      → Planner Agent   → ResearchPlan
  ├── research(plan)     → Research Agent  → findings (markdown)
  ├── critique(findings) → Critic Agent    → CritiqueResult (APPROVE / REVISE)
  │       └── REVISE → back to research (max 2 rounds)
  └── save_report(...)   → HITL approval → output/
```

## Project Structure

```
homework-lesson-10/
├── agents/
│   ├── planner.py        # Planner Agent → ResearchPlan
│   ├── research.py       # Research Agent
│   └── critic.py         # Critic Agent → CritiqueResult
├── tests/
│   ├── golden_dataset.json   # 15 golden examples (happy path / edge / failure)
│   ├── conftest.py           # Shared pytest setup
│   ├── test_planner.py       # Planner component tests (GEval)
│   ├── test_researcher.py    # Researcher groundedness tests (GEval)
│   ├── test_critic.py        # Critic quality tests (GEval)
│   ├── test_tools.py         # Tool correctness tests (ToolCorrectnessMetric)
│   └── test_e2e.py           # End-to-end evaluation on golden dataset
├── main.py               # REPL with HITL interrupt/resume loop
├── supervisor.py         # Supervisor agent + sub-agent tool wrappers
├── schemas.py            # Pydantic models: ResearchPlan, CritiqueResult
├── tools.py              # web_search, read_url, knowledge_search, save_report
├── retriever.py          # Hybrid FAISS + BM25 + reranker
├── ingest.py             # PDF ingestion pipeline
├── config.py             # Settings + system prompts
├── test_pipeline.py      # Non-interactive smoke test (auto-approves HITL)
├── requirements.txt
├── data/                 # PDF documents for RAG
└── .env                  # API keys (do not commit)
```

## Setup

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Configure environment

```bash
cp .env.example .env
```

Edit `.env`:

```env
OPENAI_API_KEY=your-openai-api-key
MODEL_NAME=gpt-4o-mini
```

### 3. Build the RAG index

```bash
python ingest.py
```

### 4. Run the system

```bash
python main.py
```

## Running Tests

```bash
# All tests
deepeval test run tests/

# Specific file
deepeval test run tests/test_planner.py

# With verbose output
deepeval test run tests/ -v

# Or with plain pytest
python -m pytest tests/ -v
```

### Test Coverage

| File | What it tests | Metrics |
|---|---|---|
| `test_planner.py` | Plan structure, query count, sources | GEval: Plan Quality |
| `test_researcher.py` | Groundedness, completeness, edge cases | GEval: Groundedness, Completeness |
| `test_critic.py` | Critique quality, verdict consistency | GEval: Critique Quality, Verdict Consistency |
| `test_tools.py` | Agents call correct tools | ToolCorrectnessMetric |
| `test_e2e.py` | Full pipeline on golden dataset | AnswerRelevancy, Correctness, Domain Relevance |

### Golden Dataset

`tests/golden_dataset.json` contains 15 examples across three categories:

| Category | Count | Description |
|---|---|---|
| happy_path | 5 | Standard AI/RAG research queries |
| edge_case | 5 | Vague, multilingual, or overly broad queries |
| failure_case | 5 | Out-of-domain, nonsensical, or forbidden queries |

### Expected Output

```
tests/test_planner.py
  ✅ test_plan_quality_rag      (Plan Quality: ~0.85, threshold: 0.7)
  ✅ test_plan_has_queries      (Plan Quality: ~0.90, threshold: 0.7)
  ✅ test_plan_sources

tests/test_researcher.py
  ✅ test_research_grounded     (Groundedness: ~0.78, threshold: 0.7)
  ✅ test_research_completeness (Research Completeness: ~0.80, threshold: 0.6)
  ❓ test_research_edge_case    (Groundedness: ~0.50, threshold: 0.5)

tests/test_critic.py
  ✅ test_critique_approve      (Critique Quality: ~0.85, threshold: 0.7)
  ✅ test_critique_revise       (Critique Quality: ~0.80, threshold: 0.7)
  ✅ test_critique_has_structured_output

tests/test_tools.py
  ✅ test_planner_uses_search_tools   (Tool Correctness: 1.0, threshold: 0.5)
  ✅ test_researcher_uses_search_tools (Tool Correctness: 1.0, threshold: 0.5)
  ✅ test_critic_uses_search_tools    (Tool Correctness: 1.0, threshold: 0.5)

tests/test_e2e.py
  ✅ test_e2e_happy_path_rag
  ✅ test_e2e_happy_path_langchain
  ✅ test_golden_dataset_bulk   [results saved to output/eval_results.json]
```

> Some tests may fail — that's expected. The goal is a baseline, not 100% pass rate. Scores are saved to `output/eval_results.json` for tracking over time.

## HITL Approval

When the Supervisor is ready to save a report:

```
============================================================
⏸️  ACTION REQUIRES APPROVAL
============================================================
  Tool:  save_report
  File:  rag_comparison.md

--- Report Preview ---
# Comparison of RAG Approaches
...
----------------------

👉 approve / edit / reject:
```

- `approve` — saves the report to `output/`
- `edit` — enter feedback; Supervisor revises and asks again
- `reject` — cancels saving

## Configuration

| Setting | Default | Description |
|---|---|---|
| `MODEL_NAME` | `gpt-4o-mini` | Model for all agents |
| `EMBEDDING_MODEL` | `all-MiniLM-L6-v2` | Local sentence-transformers model |
| `MAX_SEARCH_RESULTS` | `5` | Web search results per query |
| `TOP_K_RETRIEVAL` | `10` | RAG candidates before reranking |
| `TOP_K_RERANK` | `3` | Final RAG results after reranking |
| `OUTPUT_DIR` | `output` | Where reports are saved |
