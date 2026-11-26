# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

AutoClean AI: upload messy CSV/Excel/JSON data and get back cleaned, encoded,
normalized, model-ready data plus a full audit trail of every change made.
The central design constraint is **no silent data loss** — every pipeline
step must report exactly what it changed, and the orchestrator aborts
(`DataLossError`) rather than continue if a step changes the row count
without being explicitly configured to do so.

`backend/` is a FastAPI service wrapping a pandas/scikit-learn pipeline
(usable standalone as a library too). `frontend/` is a React + TypeScript
(Vite) UI that drives it.

## Commands

Backend (Python 3.11+). Always use the venv at `backend/.venv` — never
`pip install` into the global/Anaconda environment, it silently downgrades
unrelated tools (this has already broken streamlit/litellm once):
```bash
cd backend
python -m venv .venv                                    # first time only
./.venv/Scripts/pip install -r requirements.txt          # first time / after requirements.txt changes
./.venv/Scripts/python -m uvicorn app.main:app --reload --port 8000   # dev server
./.venv/Scripts/python -m pytest tests/ -v                             # all tests
./.venv/Scripts/python -m pytest tests/test_scaling.py -v               # single test file
./.venv/Scripts/python -m pytest tests/test_cleaning.py::test_impute_missing_never_drops_rows -v  # single test
```
`requirements.txt` uses `>=` floors, not exact pins — this is
intentional so `pip install` inside the isolated venv doesn't need to
downgrade anything. It's fine for the venv to end up with much newer
majors (e.g. pandas 3.x, numpy 2.x) than were current when this project
was built; the test suite is the source of truth for compatibility, not
the pinned versions.

Frontend (Node):
```bash
cd frontend
npm install
npm run dev          # Vite dev server, default http://localhost:5173
npm run build         # tsc -b && vite build (also serves as the typecheck step)
npx tsc --noEmit      # typecheck only
```

The frontend's API base URL is hardcoded in `frontend/src/api/client.ts`
(`API_BASE = "http://127.0.0.1:8000"`) — the backend must be running there
for the UI to work. CORS in `backend/app/main.py` only allows
`localhost:5173` / `127.0.0.1:5173`; update both places together if either
port changes.

## Architecture

### Pipeline module contract (`backend/app/core/pipeline/`)

Every transformation module (`cleaning.py`, `outliers.py`, `encoding.py`,
`feature_engineering.py`, `scaling.py`) exposes functions with the shape
`(df, **options) -> (new_df, StepReport)`. Internally they call
`app.core.audit.run_step(df, step_name, description, fn)`, where `fn`
receives a **defensive copy** of the input and returns
`(new_df, extra_details, warnings)`. This is the pattern to follow for any
new pipeline step — never mutate the input df in place, and always surface
what changed via `details`/`warnings` rather than silently doing it.

`combine.py` and `synthetic.py` don't fit that single-dataframe contract
(they take multiple sources / produce net-new rows), so they build their
`StepReport` by hand instead of going through `run_step` — see those files
for the pattern if you add another multi-input step.

### Profiling drives every downstream decision

`profiling.py`'s `profile_column` infers a semantic `kind` (numeric /
boolean / datetime / categorical / text / identifier / empty) per column,
and every other module (cleaning, outliers, encoding, feature_engineering,
scaling) re-profiles the dataframe at the start of its step and branches on
`kind`. Profiling checks the **actual dtype first** (bool/datetime64/numeric)
before falling back to string-convertibility heuristics on object columns —
this matters because steps re-profile after `coerce_types` has already
converted columns to real dtypes, and heuristics that assume raw strings
(e.g. `pd.to_numeric` on a datetime64 column silently succeeds by casting to
epoch nanoseconds) will misclassify already-typed columns if you skip the
dtype check.

### Orchestrator invariant enforcement (`orchestrator.py`)

`run_pipeline(df, config)` runs steps in a fixed order (coerce_types →
impute_missing → handle_duplicates → handle_outliers → encode_categoricals →
engineer_features → scale_features) and calls `_assert_row_invariant` after
each one. Steps in `_ROW_PRESERVING_STEPS` must not change row count at all;
`handle_duplicates`/`handle_outliers` are only allowed to *decrease* rows,
and only when their config explicitly requests it (`dedupe=True` /
strategy=`"remove"`); `combine`/`synthetic` steps are only allowed to
*increase* rows. Any other row-count change raises `DataLossError` and the
whole run aborts — this is the mechanism that makes "no data loss" an
enforced guarantee rather than a convention. `run_pipeline_multi_source`
composes `combine.combine_datasets` with `run_pipeline` for the
upload-multiple-files-then-clean flow.

### LLM layer is stubbed, not wired

`llm_advisor.py` defines an `AdvisorBackend` protocol
(`suggest_column_role`, `explain_step`) currently satisfied by
`HeuristicAdvisor`, a rule-based stand-in with no network calls. It's
called from the API layer for UI-facing suggestions/explanations only —
nothing in the deterministic pipeline depends on it. Swapping in a real
Claude API call means changing `_STUB_ADVISOR` in this one file.

### API / session layer

`services/session_store.py` is an in-memory `dict[id, DatasetRecord]`
(single-process, no persistence) — every upload, combine result, pipeline
result, and synthetic result gets its own `dataset_id`, and derived
datasets track `parent_id` + optionally an `AuditTrail`. `api/routes_dataset.py`
handles upload/profile/preview/audit/download; `api/routes_pipeline.py`
handles run/combine/synthetic/suggestions; `api/routes_assistant.py` handles
recommend/chat. Routes build dataframes into JSON via `df.to_json(...)`
(not plain `.to_dict()`/`json.dumps`) because pandas' own encoder is what
correctly handles NaN/NaT/Timestamp/numpy scalar types.

### Algorithm recommender & chat assistant (also rule-based, not LLM)

`recommender.py`'s `recommend_algorithms(df, target_column=None)` reuses
`profiling.profile_dataframe` (don't re-derive column stats), auto-detects
a target column (name hints like `label`/`target`/`y` first, then the first
low-cardinality boolean/categorical column, else `None` → clustering),
classifies the problem type, computes dataset characteristics (row/feature
counts, class balance, cardinality, outliers), and scores a fixed candidate
list per problem type — every score adjustment carries a plain-English
reason, there are no unexplained numbers. `chat_assistant.py`'s
`answer_question(...)` sits on top: keyword-based intent detection
(algorithm/model/train → calls the recommender; missing/null/clean →
reads profiling + the audit trail's `impute_missing` step; outlier →
reads `ColumnProfile.outlier_count`; else → a summary) produces a templated
reply with real computed numbers interpolated. Both are stateless per call
and read whatever dataset the frontend currently has selected — this is
how the assistant "sees the data." No LLM, no API key, same pattern as
`llm_advisor.py`.

### Frontend data flow

`App.tsx` owns all state (dataset list, selected dataset, profile, preview,
pipeline config, audit trail) and passes it down; there's no separate state
management library. `api/client.ts` is the only place that talks to the
backend — components receive data/callbacks as props. `types.ts` mirrors
the backend's JSON shapes (including `DEFAULT_PIPELINE_CONFIG`, which must
stay in sync with `orchestrator.PipelineConfig`'s defaults).

`ChatAssistant.tsx` gets the currently-selected `dataset_id`/name as props
from `App.tsx` — every message it sends is answered against whatever
dataset is selected elsewhere in the app, there's no separate data-picker
inside the chat widget. Voice I/O (`hooks/useVoice.ts`) wraps the browser's
native `SpeechRecognition`/`speechSynthesis` Web APIs (no dependency, no
official TS types for `SpeechRecognition` either — the hook declares the
minimal ambient shape it needs); both `isRecognitionSupported` and
`isSynthesisSupported` are feature-detected so the mic/speaker buttons just
don't render on browsers without support, rather than erroring.

The visual theme (dark glassmorphism, animated canvas particle background
in `AnimatedBackground.tsx`, framer-motion panel transitions, pointer-tilt
via `hooks/useTilt.ts` on `AlgoCard.tsx`) is CSS/canvas/framer-motion only
— no react-three-fiber or WebGL scene graph, kept intentionally lightweight
for cross-browser reliability.
