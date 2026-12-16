# QueryIQ setup and administration

See the [project README](../README.md) for the retail demo, project overview, and documentation index.

Ask questions about your data in plain language and get a chart. Everything runs on your own machine or
server: a small language model on the CPU, no GPU, no internet after the one-time model download, and your
data never leaves it. Built from the patent *"A System and Method for Privacy-Preserving Offline
Language-to-Visualization Conversion"*.

* **For people who ask questions:** a web app with sign-in, chats, charts, an explanation of how each answer was read, and export to Power BI or CSV.
* **One-click Power BI (Windows):** download the helper from an answer's "Open in Power BI" hint, run `install.bat` once, and the button then opens the chart in Power BI Desktop. Elsewhere it downloads the project.
* **Ask in the words you use:** "Q1 FY25", "financial year 2024-25", "make it a pie chart", "now only for Technology". The financial year starts in April unless the dataset says otherwise.
* **For people who own the data:** upload files, say what each column means, and teach it your business: your own metrics, rules, financial year and examples.
* **For the project report:** [`docs/ARCHITECTURE.md`](ARCHITECTURE.md) (design, security, patent claim map) and [`docs/EVAL.md`](EVAL.md) (accuracy, measured honestly).

## Quick start

Run all commands from the repository root. Use Python 3.11 or later and Node.js 24 with npm. The first run needs internet access to install dependencies
and download the models.

```powershell
.\start.bat
```

```bash
bash start.sh
```

That script creates a virtual environment, installs everything, downloads the models (about 525 MB), builds the web
app, and starts the server at **http://127.0.0.1:8000**. Open it, create the administrator account, click
**Try the retail demo**, and ask something like *"monthly sales for 2024 by category"*.

For manual setup on macOS or Linux, run the following from the repository root.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[dev]"
python scripts/download_model.py
(cd web && npm ci && npm run build)
python -m queryiq.server
```

For manual setup in Windows PowerShell, run the following from the repository root.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install llama-cpp-python --extra-index-url https://abetlen.github.io/llama-cpp-python/whl/cpu
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
.\.venv\Scripts\python.exe scripts\download_model.py
npm --prefix web ci
npm --prefix web run build
.\.venv\Scripts\python.exe -m queryiq.server
```

## Using it

1. Open **Datasets → New dataset** and drop CSV, TSV, Excel (.xlsx), Parquet, or SQLite files.
   Column types and the joins between tables are guessed; check them on **Columns**.
2. **Definitions:** describe the data in a sentence, set the financial-year start, add your own **metrics**
   (`profit_margin = SUM(profit) / SUM(sales_amt)`), **calculated columns** and **business rules**
   ("always leave out cancelled orders", or "high value" means sales of 1000 or more). Each formula is checked live.
3. **Ask.** Each answer has a chart, a **How I read this** panel, **Open in Power BI**, **Download CSV**, and 👍/👎.
   **Mark as correct** turns an answer into an example the assistant learns from.
4. **Administration** (administrators): add people, reset passwords, review answers people flagged.

**Open in Power BI** downloads a project. Unzip it on a Windows machine and open the `.pbip` file in Power BI Desktop
(free). If Desktop asks, enable *Options → Preview features → Power BI Project (.pbip) save option* and *Store reports
using enhanced metadata format (PBIR)*, then reopen. The data is embedded in the file; nothing is uploaded.
The generated files are validated against Microsoft's published schemas (`python scripts/validate_pbip.py`), but
**have not yet been opened in Power BI Desktop** — please test that on your Windows laptop.

## Running it for a team

```bash
QUERYIQ_HOST=0.0.0.0 QUERYIQ_PORT=8000 QUERYIQ_SECURE_COOKIES=1 python -m queryiq.server
```

Put it behind your company's HTTPS reverse proxy (the app does not do TLS itself), and set `SECURE_COOKIES` when it is.
Everything is stored under `data/server/` — **back that folder up**; it holds the users, datasets and chats.

| Setting (environment variable) | Default | Meaning |
|---|---|---|
| `QUERYIQ_HOST` / `QUERYIQ_PORT` | `127.0.0.1` / `8000` | where to listen |
| `QUERYIQ_DATA_DIR` | `data/server` | database, uploads, logs |
| `QUERYIQ_MODEL_PATH` | `models/queryiq-q4_k_m.gguf` if present, else `models/qwen2.5-0.5b-instruct-q4_k_m.gguf` | language model (the first is the fine-tuned one, see `docs/FINETUNING.md`) |
| `QUERYIQ_PROMPT_STYLE` | `compact` for the fine-tuned model, `full` for the original | `compact` leaves out the fixed examples (the original model needs `full`) |
| `QUERYIQ_RULES` | `always` | `fired`: the model decides the question type when no keyword fires (for the fine-tuned model) |
| `QUERYIQ_EMBEDDINGS` | `1` | match unknown words by meaning (uses the 35 MB model if present) |
| `QUERYIQ_N_THREADS` | automatic | CPU threads for the model; use the number of fast cores |
| `QUERYIQ_MODEL_TIME_BUDGET_S` | `30` | give up on a stalled generation |
| `QUERYIQ_MAX_UPLOAD_MB` | `200` | upload size cap |
| `QUERYIQ_SESSION_HOURS` | `12` | sign-in lifetime |
| `QUERYIQ_SECURE_COOKIES` | `0` | set to `1` behind HTTPS |

Administrator tools from the command line: `python -m queryiq.server create-user NAME --admin` and
`python -m queryiq.server reset-password NAME`. Server logs are in `data/server/logs/server.log`.

## Developing

Run the Python checks from the repository root with the virtual environment active.

```text
python -m pytest
python eval/run_eval.py --set heldout4
python scripts/check_offline.py
```

Run the frontend checks from `web/`.

```text
npm ci
npm run typecheck
npm test
npm run build
```

For frontend development, start the Python server and run `npm run dev` from `web/` in a second terminal.
Vite serves the frontend on port 5173 by default and proxies `/api` to port 8000.

| Folder | What is in it |
|---|---|
| `src/queryiq/` | the Python package (see `docs/ARCHITECTURE.md`) |
| `web/` | the React + TypeScript app |
| `eval/` | gold and held-out question sets |
| `scripts/` | model download, demo data, offline check, Power BI schema check |
| `tests/` | automated tests |
| `data/synthetic/` | the demo retail data (seeded, regenerate with `scripts/make_synthetic_data.py`) |

## Current limits

The app automatically uses the round 2 fine-tuned model when its GGUF is present and falls back to the base model
otherwise. See the [fine-tuning report](FINETUNING.md) for model setup and the [evaluation report](EVAL.md)
for accuracy limits. Tableau export and single sign-on are pending. Power BI Desktop compatibility and performance
on an 8 GB machine still need verification.
