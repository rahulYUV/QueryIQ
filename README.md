# QueryIQ — Offline AI Data Analytics

<p align="center">
  A privacy-preserving, offline natural-language analytics platform powered by local language models and DuckDB.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/React-TypeScript-61DAFB?style=flat-square&amp;logo=react&amp;logoColor=black" alt="React and TypeScript">
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?style=flat-square&amp;logo=fastapi&amp;logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/DuckDB-Analytics-FFF000?style=flat-square" alt="DuckDB">
</p>

---

## Table of Contents

- [Introduction](#introduction)
- [Features](#features)
- [Getting Started](#getting-started)
- [Use Your Own Data](#use-your-own-data)
- [Export Results](#export-results)
- [How It Works](#how-it-works)
- [Technology Stack](#technology-stack)
- [Tests and Evaluation](#tests-and-evaluation)
- [Project Structure](#project-structure)
- [Project Documentation](#project-documentation)
- [Author](#author)

## Introduction

**QueryIQ** is a privacy-preserving, natural-language data analytics platform that transforms ordinary questions into meaningful visual insights.

Instead of writing complex SQL queries or manually creating charts, users can simply ask questions about their data in plain English and receive:

- Interactive visualizations.
- Structured result tables.
- Natural-language explanations.
- Context-aware follow-up analysis.

QueryIQ uses a small language model running locally on the CPU to interpret user questions, while DuckDB executes analytical queries directly against the imported datasets.

Once the initial setup and model downloads are complete, the application can operate completely offline on the computer or server hosting QueryIQ.

QueryIQ is a final-year project based on the faculty specification [A System and Method for Privacy-Preserving Offline Language-to-Visualization Conversion](<Comp Spec_Privacy-Preserving Offline Language_18.02.2026.docx>).

## Features

- **Natural Language to SQL:** Ask questions about datasets using everyday language.
- **Local AI Processing:** Run lightweight language models locally without depending on external AI APIs.
- **Interactive Visualizations:** Automatically generate charts using Vega-Lite.
- **Tabular Results:** Explore query results through structured tables.
- **Context-Aware Follow-ups:** Refine previous questions without starting from scratch.
- **Multi-Format Data Import:** Upload CSV, TSV, Excel (.xlsx), Parquet, and SQLite files.
- **Multi-Table Support:** Work with multiple related tables within a dataset.
- **Smart Column Mapping:** Configure column roles, descriptions, synonyms, and relationships.
- **Business Definitions:** Define reusable metrics, calculated columns, and business rules.
- **Offline Execution:** Perform analytical operations without requiring an internet connection after setup.
- **Result Export:** Download analytical results as CSV or export them into Power BI project archives.
- **Dataset Management:** Keep datasets private or share them with other users.
- **Answer Validation:** Mark correct answers to improve consistency for similar questions.
- **Administration:** Manage accounts, reset passwords, and review flagged answers.

## Getting Started

### Prerequisites

Make sure the following software is installed:

| Requirement      | Version                  |
| ---------------- | ------------------------ |
| Python           | 3.11 or later            |
| Node.js          | 24                       |
| npm              | Included with Node.js    |
| Operating System | Windows, macOS, or Linux |
| Hardware         | CPU  |

**Note:** The first launch requires an internet connection to install dependencies and download approximately 525 MB of model files.

### Run the Application

Start from the QueryIQ project folder.

**Windows (PowerShell)**

```powershell
Set-Location queryiq
.\start.bat
```

**macOS / Linux**

```bash
cd queryiq
bash start.sh
```

The launcher automatically:

1. Creates a Python virtual environment.
2. Installs the required dependencies.
3. Downloads the base language model and term-matching model if the base model is missing.
4. Builds the frontend when necessary.
5. Starts the application server.

### Access the Application

Once the server starts, open [http://127.0.0.1:8000](http://127.0.0.1:8000).

Follow these steps to explore QueryIQ:

1. Create your first administrator account.

2. Navigate to **Datasets**.

3. Select **Try the retail demo**.

4. Open the **Ask** section.

5. Enter the following query:

   ```text
   Show monthly sales for 2024 by category.
   ```

6. Try a contextual follow-up:

   ```text
   Now only for Technology.
   ```

7. Expand **How I read this** to understand how the question was interpreted.

8. Use **Download CSV** to export the result.

For manual installation, Windows Power BI integration, and team deployment, refer to the [Application README](queryiq/README.md).

## Use Your Own Data

QueryIQ allows users to analyze their own datasets.

### 1. Upload Datasets

Navigate to **Datasets**, select **New dataset**, and upload files in supported formats:

- CSV
- TSV
- Excel (.xlsx)
- Parquet
- SQLite

Multiple tables can be included in a single dataset.

### 2. Configure Columns

In **Columns**, you can review and update the dataset configuration.

- Review automatically inferred column roles.
- Configure relationships and joins.
- Add column descriptions.
- Define synonyms for commonly used business terms.

### 3. Define Business Rules

Use the **Definitions** section to configure:

- Fiscal-year start month.
- Reusable business metrics.
- Calculated columns.
- Custom business rules.

For example, a profit margin metric can be defined as:

```sql
SUM(profit) / NULLIF(SUM(sales_amt), 0)
```

This assumes the relevant columns are available in the dataset.

### 4. Ask Questions

Use the **Ask** interface to explore:

- Trends and patterns.
- Comparisons.
- Distributions.
- Proportions.
- Rankings.
- Aggregated summaries.

You can also ask follow-up questions to refine results or request different visualizations.

Dataset editors can use **Mark as correct** to save validated answers as examples for similar questions.

### Dataset Privacy

Datasets can be configured as private or shared.

Administrators can:

- Create user accounts.
- Reset passwords.
- Review flagged answers.

By default, QueryIQ stores application state and imported datasets under:

```text
queryiq/data/server/
```

## Export Results

QueryIQ provides options to export analytical results.

| Feature          | Description                                                     |
| ---------------- | --------------------------------------------------------------- |
| Download CSV     | Export the result table as a CSV file.                          |
| Open in Power BI | Download a Power BI project archive containing the result data. |
| Windows Helper   | Optionally open the generated project in Power BI Desktop.      |

**Note:** Generated Power BI project files have passed schema checks. Opening them directly in Power BI Desktop remains pending validation, as documented in the [Patent Claim Map](queryiq/docs/PATENT_MAP.md).

## How It Works

### System Architecture

```mermaid
flowchart LR
    Ask(["Plain-language question"])
    Frame["Local model<br/>Fills a query frame"]
    SQL["Python<br/>Applies rules, builds and checks SQL"]
    DB[("DuckDB<br/>Queries local data")]
    Answer(["Chart, table, and explanation"])

    Ask --> Frame --> SQL --> DB --> Answer

    classDef endpoint fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E
    classDef processing fill:#EDE9FE,stroke:#7C3AED,color:#3B0764
    classDef data fill:#D1FAE5,stroke:#059669,color:#064E3B
    class Ask,Answer endpoint
    class Frame,SQL processing
    class DB data
```

QueryIQ resolves dates and dataset terms before calling the model. Vega-Lite renders the chart from the query results.

### Model Configuration

The standard setup downloads:

- **Qwen2.5-0.5B-Instruct** – Base language model.
- **Term-Matching Model** – Supports matching user terminology with dataset fields.

QueryIQ can also use a fine-tuned model.

To enable the fine-tuned Round 2 model, place the following file at the specified location:

```text
queryiq/models/queryiq-q4_k_m.gguf
```

When available, QueryIQ automatically prefers this model over the default base model.

For details about obtaining or reproducing the fine-tuned model, refer to the [Fine-Tuning Report](queryiq/docs/FINETUNING.md).

## Technology Stack

| Layer              | Technologies                     |
| ------------------ | -------------------------------- |
| Frontend           | React, TypeScript, Vite          |
| Backend            | Python, FastAPI                  |
| Query Engine       | DuckDB                           |
| Language Model     | Qwen2.5-0.5B-Instruct, llama.cpp (GGUF) |
| Visualization      | Vega-Lite                        |
| Data Processing    | pandas, PyArrow                  |
| Testing            | pytest, Vitest                   |
| Package Management | pip, npm                         |

## Tests and Evaluation

QueryIQ includes automated tests and evaluation tools to validate its analytical pipeline and offline capabilities.

### Backend Tests

Run the following commands from the `queryiq/` directory with the Python environment active and dependencies and models installed:

```bash
python -m pytest
```

### Offline Validation

```bash
python scripts/check_offline.py
```

This test executes real-model queries while network connections are blocked, validating the offline execution capability.

### Model Evaluation

```bash
python eval/run_eval.py --set heldout4
```

### Frontend Tests

From the `queryiq/web/` directory:

```bash
npm ci
npm run typecheck
npm test
npm run build
```

### Evaluation Results

The recorded held-out retail evaluation used the default rules mode (`always`).

| Evaluation Metric      | Result |
| ---------------------- | ------ |
| Test Cases             | 233    |
| Base Model Accuracy    | 84.1%  |
| Round 2 Model Accuracy | 84.1%  |

**Important:** Actual accuracy depends on the dataset schema, available definitions, business rules, and how users phrase their questions.

For detailed results, dataset-wise comparisons, and limitations, see the [Evaluation Report](queryiq/docs/EVAL.md).

## Project Structure

```text
QueryIQ/
├── queryiq/
│   ├── src/queryiq/
│   │   ├── core/        # Question-to-answer pipeline
│   │   ├── data/        # Dataset import and preparation
│   │   ├── nlu/         # Question interpretation and model inference
│   │   ├── query/       # Query frames and SQL generation
│   │   ├── server/      # FastAPI application
│   │   └── viz/         # Chart selection and exports
│   ├── web/             # React and TypeScript frontend
│   ├── data/synthetic/  # Retail demo CSV files
│   ├── tests/
│   ├── eval/
│   ├── scripts/
│   ├── finetune/
│   └── docs/
└── README.md
```

## Project Documentation

Explore the additional documentation for more technical details:

- [Architecture Documentation](queryiq/docs/ARCHITECTURE.md)
- [Evaluation Results and Limitations](queryiq/docs/EVAL.md)
- [Fine-Tuning Report](queryiq/docs/FINETUNING.md)
- [Patent Claim Map](queryiq/docs/PATENT_MAP.md)
- [Functionality Mapping Spreadsheet](<Functionality_Mapping_Table (1).xlsx>)
- [Application README](queryiq/README.md)

## Author

<p align="center">
  <a href="https://github.com/rahulYUV">
    <img src="https://wsrv.nl/?url=avatars.githubusercontent.com%2Fu%2F138332085&amp;w=128&amp;h=128&amp;fit=cover&amp;mask=circle&amp;output=png" width="64" height="64" alt="Rahul Kumar's GitHub profile photo">
  </a>
  <br>
  <strong>Rahul Kumar</strong>
  <br>
  Software Developer | Backend Development | AI &amp; Data Analytics
  <br>
  <a href="https://github.com/rahulYUV">GitHub profile</a>
</p>
