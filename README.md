# AI-powered Last-Mile Delivery Exception Handling Automation

A proof-of-concept **multi-agent system built with LangGraph** that automates end-to-end handling of last-mile
delivery exceptions — from ingesting noisy delivery logs, through triage and resolution, to personalized customer
notifications and supervisor escalation.

| | |
| --- | --- |
| **Notebook (code + outputs)** | [`Project_3_Full_CODE.ipynb`](Project_3_Full_CODE.ipynb) |
| **HTML report** | [`Project_3_Full_CODE.html`](Project_3_Full_CODE.html) — download and open in a browser to view the full run without Jupyter |
| **Reference implementation** | [ladislav-lettovsky/ai-delivery-exception-system](https://github.com/ladislav-lettovsky/ai-delivery-exception-system) |

---

## Problem

Roughly 10% of last-mile shipments hit an exception — failed attempts, address mismatches, damaged packages,
refused deliveries, weather delays. Handling them manually (reading driver notes, checking customer profiles and
the operations playbook, deciding on a resolution, drafting the customer message) is slow, inconsistent, and
expensive, and it leads to missed or unnecessary supervisor escalations and preventable customer churn.

## Solution — multi-agent architecture

| Component | Type | Role |
| --- | --- | --- |
| **Preprocessor** | Deterministic | Deduplicates scans, consolidates multi-row shipments, blocks prompt injection, filters routine noise, fetches context via tools |
| **Orchestrator** | Deterministic | Central router — controls the flow, the Critic revision loop (max 2), and enforces automatic escalation rules |
| **Resolution Agent** | LLM (`gpt-4o-mini`) | Classifies exception vs. noise and chooses `RESCHEDULE` / `REROUTE_TO_LOCKER` / `REPLACE` / `RETURN_TO_SENDER`, citing playbook pages |
| **Communication Agent** | LLM (`gpt-4o-mini`) | Writes a tier-appropriate customer notification — the only agent with access to the customer's name |
| **Critic Agent** | LLM (`gpt-4o`) | Validates the resolution (ACCEPT / REVISE / ESCALATE) and the customer message (ACCEPT / ESCALATE) |
| **Finalize** | Deterministic | Packages the final decision and measures latency |

```text
Delivery logs ─► Preprocessor ─► Orchestrator ─► Resolution Agent ─► Critic (resolution)
                                     │  ▲              ◄── REVISE (max 2x) ──┘
                                     │  └── every agent reports back to the Orchestrator
                                     ├──► Communication Agent ─► Critic (communication)
                                     └──► Finalize (+ escalation flag)
```

### Tools

| Tool | Source | Purpose |
| --- | --- | --- |
| `read_delivery_logs` | `delivery_logs.csv` | Read raw delivery events |
| `lookup_customer_profile` | `customers.db` (SQLite) | Tier, channel, exception history, credit — name only when `include_pii=True` |
| `check_locker_availability` | `customers.db` (SQLite) | Locker eligibility by zip code, package size and capacity |
| `search_playbook` | Chroma vector store over the PDF | RAG retrieval of playbook sections with page numbers |
| `check_escalation_rules` | Pure Python | Deterministic AUTOMATIC / DISCRETIONARY escalation triggers |

### Key design decisions

- **Guardrails at multiple layers** — prompt-injection screening before any LLM call, a noise filter that skips LLM processing for routine events, Pydantic-validated outputs with safe fallbacks, and a deterministic rule engine as the authoritative escalation backstop.
- **RAG-grounded decisions** — the Resolution Agent and Critic reason over retrieved playbook sections and cite page numbers.
- **PII isolation** — only the Communication Agent sees the customer's name.
- **Cost-effective model pairing** — `gpt-4o-mini` for generation, `gpt-4o` for validation and LLM-as-a-Judge evaluation.

## Results

Evaluated on 10 shipments against hand-labelled ground truth:

| Metric | Result |
| --- | --- |
| Task Completion Rate (classification + resolution + tone all correct) | **100%** (10/10) |
| Escalation Accuracy (noise excluded) | **100%** (8/8) |
| Tool Call Accuracy | **100%** (10/10) |
| Reasoning Trajectory Coherence (LLM-as-a-Judge, 1–5) | **4.8 / 5** |
| Avg. Latency per Shipment | **6.66 s** (~8.3 s per exception, ~0.01 s for noise) |

| Shipment | Scenario | Outcome |
| --- | --- | --- |
| SHP-001 / SHP-010 | Delivered / routine depot scan | Filtered as noise in < 0.01 s, no LLM calls |
| SHP-002 | VIP, 2nd attempt, duplicate scan, locker full | RESCHEDULE, FORMAL, escalated (VIP rule) |
| SHP-003 | Address not found, Standard customer | RESCHEDULE, CASUAL, not escalated — asks the customer to confirm the address |
| SHP-004 | Damaged fragile package, VIP | REPLACE, FORMAL, escalated |
| SHP-005 | 3rd failed attempt, locker full | REROUTE_TO_LOCKER, CASUAL, escalated (3rd-attempt rule) |
| SHP-006 | Refused delivery | RETURN_TO_SENDER, CASUAL, not escalated |
| SHP-007 | Perishable, 5-hour weather delay, VIP | REPLACE, FORMAL, escalated (perishable > 4 h) |
| SHP-008 | Standard customer with 6 exceptions in 90 days | RESCHEDULE, CASUAL, escalated (exception-history rule) |
| SHP-009 | Leaking perishable, Premium | REPLACE, FORMAL, escalated (damaged perishable) |

Per-test-case observations follow each test case, and full conclusions, business recommendations and future scope
are at the end of the notebook / HTML report.

## Project structure

```text
.
├── Project_3_Full_CODE.ipynb          # Complete solution notebook (with outputs)
├── Project_3_Full_CODE.html           # HTML export of the executed notebook
├── Datasets Last-Mile Delivery/
│   ├── customers.db                   # SQLite: customers (12) + lockers (6)
│   ├── delivery_logs.csv              # 13 log rows, 10 unique shipments
│   ├── ground_truth.csv               # Hand-labelled expected outcomes
│   └── exception_resolution_playbook.pdf  # 10-page operations playbook (RAG source)
├── config.example.json                # Credentials template -> copy to config.json
├── pyproject.toml                     # Dependencies (managed with uv)
├── uv.lock                            # Exact, reproducible dependency versions
├── .python-version                    # Python 3.12
└── .gitignore                         # Keeps config.json (your keys) out of git
```

No database server is required — `customers.db` is a self-contained **SQLite** file opened directly with Python's
built-in `sqlite3` module.

## Getting started

### 1. Clone and install

Requires [uv](https://docs.astral.sh/uv/) (it downloads Python 3.12 automatically if needed).

```bash
git clone https://github.com/Smitraj007/-AI-powered-Last-Mile-Delivery-Exception-Handling-Automation.git
cd -- -AI-powered-Last-Mile-Delivery-Exception-Handling-Automation
uv sync
```

### 2. Add your own API keys

API keys are **not** included in this repository. Copy the template and fill in your own values:

```bash
cp config.example.json config.json        # Windows: copy config.example.json config.json
```

```json
{
    "OPENAI_API_KEY": "<your-openai-api-key>",
    "OPENAI_API_BASE": "https://api.openai.com/v1",
    "LANGCHAIN_TRACING_V2": "true",
    "LANGCHAIN_API_KEY": "<your-langsmith-api-key>",
    "LANGCHAIN_PROJECT": "last-mile-delivery-exception-handling"
}
```

| Key | Where to get it |
| --- | --- |
| `OPENAI_API_KEY` | [platform.openai.com/api-keys](https://platform.openai.com/api-keys), or the key provided by your course/organization |
| `OPENAI_API_BASE` | `https://api.openai.com/v1` for OpenAI, or the base URL provided with your course/organization key |
| `LANGCHAIN_API_KEY` | [smith.langchain.com](https://smith.langchain.com) → **Settings → API Keys → Create API Key** (starts with `lsv2_`) |
| `LANGCHAIN_TRACING_V2` | `"true"` to send traces to LangSmith; `"false"` to run without LangSmith (then any placeholder works for the key) |
| `LANGCHAIN_PROJECT` | Any name — the LangSmith project is created automatically on the first run |

All values must be strings and none may be omitted. `config.json` is git-ignored — **never commit real keys**.

### 3. Run the notebook

- **VS Code:** open `Project_3_Full_CODE.ipynb` → **Select Kernel** → **Python Environments** → the project's
  `.venv (Python 3.12)`. **Skip the first `!pip install` cell** (uv already installed everything), then run all cells.
- **Jupyter Lab:** `uv run --with jupyter jupyter lab`
- **Google Colab:** upload the notebook, `config.json`, and the `Datasets Last-Mile Delivery` folder (keep the
  folder name exactly), run the `!pip install` cell, restart the session, then run all cells below it.

The first run downloads the `BAAI/bge-small-en-v1.5` embedding model (~130 MB). A full run of the 10 test cases takes
a few minutes and costs a few cents in API usage.

## Tech stack

Python 3.12 · LangGraph · LangChain · OpenAI `gpt-4o-mini` / `gpt-4o` · LangSmith · SQLite · ChromaDB ·
HuggingFace `BAAI/bge-small-en-v1.5` · Pydantic · pandas · uv

## Acknowledgments

- **Datasets and problem statement:** course materials of the UT Austin Post-Graduate Program in AI & ML
  (Great Learning), included solely to make the project reproducible.
- **Architecture reference:** [ladislav-lettovsky/ai-delivery-exception-system](https://github.com/ladislav-lettovsky/ai-delivery-exception-system).
