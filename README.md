# YaoTan ZhiShen

This repository now runs **Phase 2** of the project: a multi-agent orchestration system built on top of the previous MVP.

## Phase 2 Highlights

- FastAPI backend with orchestrated multi-agent pipeline.
- React + Vite + TypeScript frontend remains usable with existing flow.
- Rule-based agents (no real LLM yet) with full trace logging.
- Structured audit trace for each step in `backend/storage/audit_trace.jsonl`.

## Agent Responsibilities

- `PlannerAgent`: build execution plan and select data inputs.
- `RctEvidenceAgent`: extract structured RCT evidence from parsed docs.
- `RwsEvidenceAgent`: profile uploaded RWD CSV.
- `CohortBuilderAgent`: build basic cohorts from RWD.
- `CausalInferenceAgent`: placeholder causal result via existing analysis function.
- `EconomicModelAgent`: budget impact calculation.
- `NegotiationAgent`: negotiation recommendation from evidence + economics.
- `AuditAgent`: finalize trace consistency check.

Pipeline order in `backend/app/services/evaluation_pipeline.py`:

1. PlannerAgent
2. RctEvidenceAgent
3. RwsEvidenceAgent
4. CohortBuilderAgent
5. CausalInferenceAgent
6. EconomicModelAgent
7. NegotiationAgent
8. AuditAgent
9. report_generator

## API Endpoints

- `GET /health`
- `POST /upload/document`
- `POST /upload/rwd-csv`
- `POST /drug/evaluate`
- `GET /report/{task_id}`
- `GET /tasks/{task_id}/trace`

Backward-compatible aliases are still available under `/api/v1/*` for existing frontend usage.

## Run Backend

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

## Run Frontend

```bash
cd frontend
npm install
npm run dev
```

Open: `http://localhost:5173`

## Run Tests

```bash
cd backend
pytest -q
```

## Audit Trace Fields

Each line in `backend/storage/audit_trace.jsonl` includes:

- `task_id`
- `step_id`
- `agent_name`
- `input_hash`
- `output_hash`
- `input_summary`
- `output_summary`
- `evidence_sources`
- `parameters`
- `model_version` (`rule-based-v0.1`)
- `tool_version`
- `created_at`

## How to Replace with Real LLM/RAG Later

1. Keep `run(input)->output` signatures unchanged.
2. Replace internals of `RctEvidenceAgent` / `RwsEvidenceAgent` with LLM + retrieval.
3. Keep writing audit events in each agent.
4. Compare rule-based vs LLM-based outputs by task ID and trace chain.
