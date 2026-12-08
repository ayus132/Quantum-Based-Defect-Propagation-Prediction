# Quantum-Based Defect Propagation Prediction (QDPP)

A dependency-aware software reliability system that combines directed dependency graph analytics with a **Quantum Support Vector Classifier (QSVC)** to estimate module-level defect risk and prioritize connected components for code review and regression testing.

> **Disclaimer:** Risk scores produced by this system are statistical estimates for review prioritization—not causal proof that a defect in one module caused a defect in another.

---

## Key Features

- **Multi-Source Data Ingestion & Validation:** Supports CSV, PROMISE/NASA ARFF benchmarks, and a built-in prospective Git repository miner (`mine_repo.py`) with automatic label normalization and malformed-input reporting.
- **Leakage-Safe Dependency Graph Analytics:** Builds a directed NetworkX graph ($u \rightarrow v$ means $u$ imports/depends on $v$) and computes fan-in, fan-out, PageRank, transitive dependencies, and **train-only** neighbour defect rates (verified by automated leakage tests).
- **Dual-Backend Quantum Fidelity Kernel:** Implements a `ZZFeatureMap` fidelity kernel $K(x, y) = \vert{}\langle \phi(y) \vert{} \phi(x) \rangle\vert{}^2$ with a fast, zero-dependency exact NumPy statevector simulator and drop-in parity with `qiskit-machine-learning`.
- **Decoupled Noisy-OR Propagation Layer:** Separates calibrated QSVC risk (`model_risk`) from structural dependency propagation (`propagated_risk`, depth 1–2 with decay $0.6$) via a configurable weight $\alpha \in [0, 1]$.
- **Interactive Full-Stack Dashboard:** FastAPI REST backend paired with a React + Vite dashboard for live hyperparameter tuning, custom CSV uploads, clickable SVG dependency graphs, baseline comparisons, and CSV report export.

---

## Architecture

```text
CSV / ARFF / Git Repo Miner (mine_repo.py, data.py)
        │
        ▼
Directed Dependency Graph (NetworkX: fan-in/out, PageRank, transitive deps)
        │
        ▼
Leakage-Safe Preprocessing (train-only neighbour defect rate, scaling, MI selection)
        │
        ▼
ZZFeatureMap Quantum Kernel & Class-Balanced QSVC (NumPy / Qiskit + CV tuning)
        │
        ▼
Decoupled Noisy-OR Risk Propagation (depth 1–2, configurable weight α)
        │
        ▼
FastAPI REST Backend ──▶ React + Vite Interactive Dashboard & CSV Export

```

---

## Repository Structure

```text
qdpp/
├── backend/
│   ├── app.py                  # FastAPI REST service
│   ├── run_pipeline.py         # CLI entry point
│   ├── mine_repo.py            # Prospective Git repository miner (AST + git log)
│   ├── requirements.txt        # Python dependencies
│   ├── sample_modules.csv      # Bundled 4-release demo dataset (260 modules)
│   ├── sample_edges.csv        # Bundled dependency edges (681 directed edges)
│   ├── qdpp/
│   │   ├── data.py             # CSV/ARFF loader, normalizer, validator
│   │   ├── quantum_kernel.py   # ZZFeatureMap statevector & Qiskit kernel
│   │   ├── pipeline.py         # End-to-end leakage-safe pipeline & baselines
│   │   └── risk.py             # Decoupled Noisy-OR propagation & tiering
│   └── tests/
│       └── test_core.py        # Kernel, validation, determinism & leakage tests
└── frontend/
    ├── package.json
    ├── vite.config.js
    └── src/
        ├── App.jsx             # Interactive dashboard & SVG dependency graph
        ├── main.jsx
        └── styles.css

```

---

## Quick Start

### 1. Backend Setup

```bash
cd backend
python -m venv .venv
# Linux / macOS:
source .venv/bin/activate
# Windows:
.venv\Scripts\activate

pip install -r requirements.txt

```

Run the CLI pipeline on the bundled benchmark:

```bash
python run_pipeline.py --qubits 4 --split time --backend numpy --alpha 0.5

```

Start the FastAPI server:

```bash
uvicorn app:app --reload --port 8000

```

### 2. Frontend Setup (Second Terminal)

```bash
cd frontend
npm install
npm run dev

```

Open **http://localhost:5173** in your browser.

### Optional: Qiskit Backend

To run the fidelity kernel on Qiskit instead of the built-in NumPy simulator:

```bash
pip install qiskit qiskit-machine-learning
python run_pipeline.py --backend qiskit

```

---

## Using Real-World Data

The bundled `sample_modules.csv` and `sample_edges.csv` files are synthetic and exist for offline reproducibility. Two real-data workflows are supported:

### Route A: Mine a Real Python Git Repository (Recommended)

Extracts pre-cutoff AST metrics, static imports, and commit history, then labels files touched by bug-fix commits in `(cutoff, until]`:

```bash
git clone [https://github.com/pallets/flask](https://github.com/pallets/flask) ../flask
python mine_repo.py ../flask --cutoff 2023-01-01 --until 2024-01-01 --out data/flask
python run_pipeline.py --modules data/flask/modules.csv --edges data/flask/edges.csv --split stratified

```

### Route B: Public Defect Benchmarks (PROMISE / NASA)

Accepts standard `.csv` or `.arff` files (auto-detects common label columns such as `defects`, `Defective`, or `bug`):

```bash
python run_pipeline.py --modules KC1.csv --split stratified

```

*(Without an edges file, graph features default to zero and the run evaluates defect-proneness classification only.)*

---

## Benchmark Results (Bundled Demo Dataset)

Evaluated on the 4-release benchmark (260 modules, 681 edges, 29.23% defect rate) using a **time-aware split** (train on releases 1–3, $n = 195$; test on release 4, $n = 65$; runtime: `0.842 s`, kernel: `0.269 s`):

| Model | Precision | Recall | F1-Score | PR-AUC | ROC-AUC | Prec@6 | Lift@6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **QSVC (4-qubit ZZFeatureMap)** | 0.5625 | **0.8182** | **0.6667** | 0.6720 | 0.8044 | **83.33%** | **2.46×** |
| **Logistic Regression** | **0.5862** | 0.7727 | **0.6667** | **0.7126** | **0.8256** | 66.67% | 1.97× |
| **Classical RBF SVM** | 0.5625 | **0.8182** | **0.6667** | 0.6077 | 0.8171 | 50.00% | 1.48× |
| **Majority Baseline** | 0.0000 | 0.0000 | 0.0000 | 0.4230 | 0.5063 | 50.00% | 1.48× |

*Selected 4-qubit features (train-only mutual information):* `loc`, `cyclomatic`, `pagerank`, `nbr_defect_rate`.

*Note:* Classical baselines are included as honest sanity checks; this project does not claim quantum advantage over classical models.

---

## REST API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/health` | Health check (`{"status": "ok"}`) |
| `GET` | `/api/results` | Returns cached pipeline results or executes default run |
| `POST` | `/api/run` | Re-runs pipeline with custom `n_qubits`, `reps`, `entanglement`, `split`, `alpha`, `backend`, `seed` |
| `POST` | `/api/upload` | Uploads custom `modules.csv` and optional `edges.csv` |
| `POST` | `/api/reset` | Resets to the bundled demo dataset |
| `GET` | `/api/report.csv` | Downloads all modules sorted by `combined_risk` descending |

---

## Testing

Run the automated verification suite from `backend/`:

```bash
python -m pytest -q

```

Verified invariants (`5/5 PASS`):

* Kernel unit diagonal, symmetry, bounds $[0, 1]$, and positive semi-definiteness (`test_kernel_properties`).
* Schema validation errors and warnings on malformed inputs (`test_validation_reports_problems`).
* Deterministic reproducibility across `time` and `stratified` splits (`test_pipeline_runs_and_is_reproducible`).
* Zero label leakage in neighbour features when test labels are flipped (`test_no_label_leakage_in_neighbour_feature`).

---

## Limitations

* **Synthetic Demo Data:** Results on `sample_*.csv` verify pipeline correctness, not real-world generalization.
* **Simulation Scaling:** Exact statevector simulation scales as $O(2^n)$ in qubits and $O(N^2)$ in training samples (capped at `max_train = 250`).
* **Static Imports Only:** `mine_repo.py` captures static Python AST imports and uses a keyword-based SZZ heuristic for bug-fix commits.
* **Non-Causal Proxy:** `propagated_risk` models structural exposure across dependencies rather than causal fault transmission.

---

## Author

**Ayush Srivastava** (Enrollment No.: `E23CSEU1344`)

Department of Computer Science and Engineering
