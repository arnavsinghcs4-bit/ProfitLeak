# ProfitLeak — E-Commerce Profitability Intelligence

ProfitLeak is a Python-based analytics platform designed to uncover hidden profitability problems in e-commerce order data.

High sales revenue does not necessarily translate into high profits. Discounts, cost of goods sold (COGS), shipping expenses, and payment fees can significantly reduce margins or turn seemingly successful orders into losses.

ProfitLeak processes raw order datasets, calculates financial metrics, identifies loss-making orders, estimates discount break-even points, and generates analytical reports and visualizations.

The project includes a modular Python analytics pipeline, a FastAPI backend, and a React-based interactive dashboard.

## Key Features

### 1. Data Ingestion & Validation
- Import order datasets from CSV and Excel files.
- Validate required columns and data formats.
- Support configurable source-to-standard column mappings.
- Preview uploaded datasets and suggest column mappings.
- Handle missing values, duplicate records, and invalid data.

### 2. Data Cleaning & Feature Engineering
- Normalize dates and numerical fields.
- Handle missing and invalid values.
- Engineer temporal features.
- Categorize discount percentages into configurable bands.
- Classify orders into order-size tiers.

### 3. Financial Analysis Engine

Calculate important financial metrics for individual orders:

| Metric | Calculation |
|---|---|
| Gross Sales | Original sales value |
| Discount Amount | Gross Sales × Discount |
| Net Revenue | Gross Sales − Discount Amount |
| COGS | Quantity × Unit Cost |
| Net Profit | Net Revenue − COGS − Shipping − Payment Fees |
| Profit Margin | Net Profit / Net Revenue |

When cost information is unavailable, configurable assumptions can be used to estimate COGS and shipping expenses.

### 4. Loss Detection & Diagnosis
- Identify orders with negative net profit.
- Categorize potential loss drivers:
  - Discount-driven
  - Shipping-driven
  - Cost-driven
  - Combined discount and shipping impact
- Estimate break-even discount thresholds using linear regression.
- Compare profitability across product categories and regions.

Loss-cause classifications are heuristic indicators based on configurable thresholds, not proof of causation.

### 5. Interactive Analytics Dashboard

The React dashboard provides:

- Overall profitability overview.
- Revenue and profit trends.
- Discount and margin analysis.
- Loss-making order exploration.
- Product performance rankings.
- Category and regional profitability breakdowns.
- Analytical reports and downloadable results.
- Configurable analysis settings.

### 6. Reporting & Export
Generate analytical outputs including:

- Cleaned order datasets (CSV).
- Loss-making order reports (CSV).
- Profitability pivot tables (Excel).
- Analytical summary reports (Markdown).
- Profitability visualization dashboards (PNG).

## Technology Stack

### Backend & Analytics

| Technology | Purpose |
|---|---|
| Python 3.10+ | Core programming language |
| Pandas | Data processing and analysis |
| NumPy | Numerical and vectorized calculations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| FastAPI | REST API development |
| Uvicorn | ASGI server |
| PyYAML | Configuration management |
| OpenPyXL | Excel report generation |
| Pytest | Automated testing |

### Frontend

| Technology | Purpose |
|---|---|
| React 18 | User interface |
| TypeScript | Type-safe frontend development |
| Vite | Frontend development and build |
| Tailwind CSS | Styling |
| Recharts | Interactive charts |
| Lucide React | Icons |

## Architecture

ProfitLeak uses a modular architecture that separates data processing, financial calculations, analysis, API services, and frontend presentation.

```text
                  ┌──────────────────────┐
                  │   CSV / Excel Data   │
                  └──────────┬───────────┘
                             │
                  ┌──────────▼───────────┐
                  │   Data Ingestion     │
                  │   & Validation       │
                  └──────────┬───────────┘
                             │
                  ┌──────────▼───────────┐
                  │   Data Cleaning      │
                  │   & Feature Eng.     │
                  └──────────┬───────────┘
                             │
                  ┌──────────▼───────────┐
                  │ Financial Metrics    │
                  │ Calculation Engine   │
                  └──────────┬───────────┘
                             │
                  ┌──────────▼───────────┐
                  │ Profitability        │
                  │ Analysis & Detection │
                  └──────────┬───────────┘
                             │
                ┌────────────┴────────────┐
                │                         │
       ┌────────▼────────┐       ┌────────▼────────┐
       │ CLI Reporting   │       │   FastAPI       │
       │ & Exports       │       │   Backend       │
       └─────────────────┘       └────────┬────────┘
                                          │
                                 ┌────────▼────────┐
                                 │ React Dashboard │
                                 └─────────────────┘
```

## Project Structure

```text
ProfitLeak/
├── api/
│   ├── app.py
│   ├── models.py
│   ├── service.py
│   ├── store.py
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── lib/
│   │   ├── pages/
│   │   └── App.tsx
│   ├── package.json
│   └── vite.config.ts
│
├── src/
│   └── profitleak/
│       ├── ingest.py
│       ├── clean.py
│       ├── features.py
│       ├── finance.py
│       ├── analysis.py
│       ├── visuals.py
│       ├── report.py
│       └── utils.py
│
├── scripts/
│   └── generate_sample_data.py
│
├── tests/
│   ├── test_ingest.py
│   ├── test_clean.py
│   ├── test_finance.py
│   ├── test_analysis.py
│   └── test_api.py
│
├── data/
│   ├── raw/
│   └── processed/
│
├── outputs/
├── config.yaml
├── main.py
├── requirements.txt
├── setup.py
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.10 or later
- Node.js and npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/arnavsinghcs4-bit/ProfitLeak.git
cd ProfitLeak
```

### 2. Set Up the Python Environment

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install the analytics dependencies:

```bash
pip install -r requirements.txt
pip install -e .
```

Install the API dependencies:

```bash
pip install -r api/requirements.txt
```

### 3. Generate Sample Data

```bash
python scripts/generate_sample_data.py data/raw/sample_orders.csv
```

This generates a synthetic dataset containing 10,000 e-commerce orders for experimentation.

### 4. Run the Analytics Pipeline

```bash
python main.py --input data/raw/sample_orders.csv --config config.yaml --output outputs/
```

Optional flags:

```bash
--no-plots
--exclude-returns
```

The configuration file allows customization of column mappings, cost assumptions, discount bands, and analytical thresholds.

### 5. Start the FastAPI Backend

From the project root:

```bash
uvicorn api.app:app --reload --port 8000
```

API health check:

```text
http://127.0.0.1:8000/api/health
```

Interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

### 6. Start the React Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open:

```text
http://localhost:5173
```

The Vite development server proxies `/api` requests to the FastAPI backend on port 8000.

## API Overview

| Endpoint | Purpose |
|---|---|
| `GET /api/health` | Backend health check |
| `POST /api/sample/load` | Load bundled sample dataset |
| `POST /api/upload` | Upload and preview a dataset |
| `POST /api/datasets/validate` | Validate dataset mapping |
| `POST /api/datasets` | Create a dataset session |
| `POST /api/datasets/{id}/analyze` | Execute analysis |
| `GET /api/datasets/{id}/summary` | Retrieve profitability summary |
| `GET /api/datasets/{id}/loss-orders` | Explore loss-making orders |
| `GET /api/datasets/{id}/products` | Retrieve product performance |
| `GET /api/datasets/{id}/timeseries` | Retrieve financial trends |
| `GET /api/datasets/{id}/reports` | List generated reports |

Additional endpoints provide discount analysis, heatmaps, loss-cause breakdowns, order details, settings, and report downloads.

## Testing

The repository includes automated tests for:

- Data ingestion and validation.
- Data cleaning and preprocessing.
- Financial calculations.
- Profitability analysis.
- API functionality.

Run the test suite:

```bash
pytest tests/ -v
```

## Configuration

The `config.yaml` file controls:

- Input column mappings.
- Cost estimation assumptions.
- Discount categorization thresholds.
- Loss detection thresholds.
- Reporting output filenames.
- Logging preferences.

This allows the analysis pipeline to adapt to different e-commerce dataset schemas without changing the core processing logic.

## Important Assumptions & Limitations

- Missing COGS and shipping costs may be estimated using configurable percentages.
- Discount values are expected as decimals between 0 and 1.
- Break-even discount estimates use a linear regression model and depend on the quality of the underlying data.
- Loss-cause labels are threshold-based diagnostic indicators.
- The web API currently stores dataset sessions in memory. Sessions are lost when the backend restarts.
- The local API implementation does not provide persistent multi-user dataset storage.

## Future Enhancements

- Interactive profitability forecasting.
- Machine learning-based loss prediction.
- Advanced customer profitability analysis.
- Persistent database integration.
- User authentication and access control.
- Automated profitability alerts.
- Cloud deployment and scalable data processing.

## Author

**Arnav Singh**

- GitHub: https://github.com/arnavsinghcs4-bit
- LinkedIn: https://www.linkedin.com/in/arnav-singh-1b8412454/

---

ProfitLeak was developed to explore Python-based data engineering, financial analytics, statistical analysis, REST API development, and interactive data visualization.
