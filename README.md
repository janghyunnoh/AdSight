<p align="center">
  <img src="app/static/adsight-icon.png" alt="AdSight icon" width="88" />
</p>

<h1 align="center">AdSight</h1>
<p align="center"><strong>AI Assistant for Advertising Data Analytics</strong></p>
<p align="center">Connect advertising data, compare performance, and understand what changed.</p>

## Use AdSight with ChatGPT Work

[Open AdSight](https://adsight-agent.companionablegranola8.chatgpt.site) with an authorized ChatGPT account. Connect the AdSight plugin in ChatGPT Work and provide the Lark Sheets or Wiki link you want to use. Access to the source document and the relevant connected apps is required.

AdSight combines a web workspace with natural-language data retrieval and analysis in ChatGPT Work. The published service exposes authenticated MCP tools at `/mcp`.

| Task | Workflow |
| --- | --- |
| Understand a workbook | Inspect worksheet names, headers, the first 10 rows, pivot metadata, and inferred sheet relationships. |
| Configure columns | Preview a sheet, then review GPT-suggested column roles and Korean display names. Saved names and source cells are preserved. |
| Retrieve data | Read the requested A1 ranges from Lark Sheets and follow pagination when more data is needed. |
| Analyze performance | Ask Work to calculate supported KPIs, compare periods or targets, and explain changes using the retrieved evidence. |
| Keep analysis results | Save the question, scope, summary, KPI cards, tables, and charts to the workbook's analysis results panel. Retrieve saved reports through authenticated MCP. |
| Register recurring work | Create a task through Work, then save its actual automation ID and configuration in the corresponding AdSight workbook. |
| Review task status | Apply states confirmed by successful official Work responses and review the saved registration records. |

Lark source access is read-only. Workbook context, column suggestions, analysis results, and task registration records are saved in AdSight.

### Example requests

- “Open this Lark workbook and show the first 10 rows of the advertising sheet.”
- “Explain these columns in Korean and suggest their analysis roles.”
- “Compare this week's CPA and ROAS with last week, show the supporting figures, and save the analysis.”
- “Send a weekly report to my specified recipient every Monday at 9 a.m. Korea time.”

For scheduled delivery, connect the requested delivery service and confirm that it is available to the scheduled execution. Work creates and executes the task. AdSight stores the successful registration and later confirmed states. Its saved list reflects the last recorded confirmation. Email or messaging access depends on each user's connected account and permissions.

### Components

| Component | Responsibility |
| --- | --- |
| Lark Sheets / Wiki | Source workbooks and read-only data access |
| AdSight MCP plugin | Workbook inspection, range reads, column suggestions, saved results, and registration records |
| ChatGPT Work | Conversational analysis, report composition, connected-app delivery, and task scheduling |
| Published AdSight workspace | Data configuration, visual exploration, saved analysis, and task records |
| FastAPI app in this repository | Locally runnable dashboard implementation and the walkthrough below |

The hosted Work integration has a separate deployment lifecycle. The local setup below runs the FastAPI application in this repository. Reproducing the full hosted workflow also requires its MCP service, persistence, Work plugin, and user connections.

## Product walkthrough

The following screenshots show the FastAPI dashboard workflow using the same example dataset. Click any preview to view the original 1920 × 1080 screenshot.

### 1. Connect data and review column settings

Choose a Lark worksheet and review the AI-suggested column labels, roles, and currencies before applying them. Reuse approved settings when you reconnect.

<a href="docs/images/data-setup.jpg"><img src="docs/images/data-setup.jpg" width="700" alt="Data connection steps and reviewed AI-assisted column settings"></a>

### 2. Explore a metric in the dashboard

Choose a period, grouping, and targets, then select a metric card to see its trend and target-level values. Clicking a target bar highlights its corresponding trend without changing the query filters.

<a href="docs/images/dashboard.jpg"><img src="docs/images/dashboard.jpg" width="700" alt="Dashboard with metric cards, weekly acquisition-cost trends, and company-level comparisons"></a>

### 3. Compare multiple metrics across targets

Select the metrics to compare in one table. Column headings support sorting; values, bars, and ranks are interpreted **within the same metric**, rather than across different units.

<a href="docs/images/metric-comparison.jpg"><img src="docs/images/metric-comparison.jpg" width="700" alt="Company comparison table with acquisition cost, ROI, clicks, and per-metric ranks"></a>

### 4. Inspect changes and request an AI explanation

Set analysis and reference periods plus increase/decrease thresholds. Rule-based checks compare each target's metric averages and flag changes or insufficient data. Select a result to inspect the chart, then request an AI explanation of the evidence, limitations, and follow-up checks.

<a href="docs/images/anomaly-analysis.jpg"><img src="docs/images/anomaly-analysis.jpg" width="700" alt="Period-change cards, a selected target's comparison chart, and the AI explanation request area"></a>

Additional tools include original-currency/KRW display using daily reference exchange rates, visualization image copy/export, and shared feedback tracking.

## Run locally

Run your own instance with Python 3.11 and FastAPI. You’ll need Conda and a Lark app with Sheets read permission and access to the target document. Connecting a Wiki link also requires Wiki node read permission.

```sh
git clone https://github.com/janghyunnoh/AdSight.git
cd AdSight
conda env create -f environment.yml
conda activate adsight
cp .env.example .env
```

Enter `LARK_APP_ID` and `LARK_APP_SECRET` in `.env`. Add `NVIDIA_API_KEY` to enable AI column suggestions and finding explanations. See [`.env.example`](.env.example) for optional settings.

```sh
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload --no-access-log
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000). The local app stores settings and feedback in SQLite and records document identifiers in a local connection log. Keep `.env` and the local data directory out of Git.

## Data and AI

The hosted Work workflow uses authenticated MCP tools for data retrieval and result storage. Work performs the requested analysis with the available source data. Workbook metadata confirmed by the API and relationships inferred by Work are tracked separately. Pivot dashboards expose original and Korean table views.

The local FastAPI application's AI features use the NVIDIA configuration described above.

AdSight reads source spreadsheets without modifying them. AI column suggestions use up to 10 example values per column and any context you provide. AI finding explanations use calculated metrics and supporting evidence. Review suggestions before applying them, and check the evidence before drawing conclusions about causes.

## Tests

```sh
python -m unittest discover -s tests -q
node --test tests/test_*.cjs
```
