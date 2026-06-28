# Inventory Optimization for E-Commerce Warehouse

**Automated inventory replenishment pipeline for NovaCart's East Zone Fulfillment Centre**

A predictive Random Forest demand forecasting model that optimizes safety stock levels and reorder points, maintaining a 96% service level while minimizing capital lock-in.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Key Outcomes](#key-outcomes)
3. [Methodology](#methodology)
4. [Repository Structure](#repository-structure)
5. [Tech Stack](#tech-stack)
6. [Getting Started](#getting-started)
7. [Pipeline Workflow](#pipeline-workflow)
8. [AI Usage Declaration](#ai-usage-declaration)
9. [Conclusion](#conclusion)

---

## Project Overview

This project transitions NovaCart's warehouse replenishment process from **reactive** to **data-driven**, using historical sales, inventory, product, and supplier data to forecast demand and set inventory policy systematically.

The solution implements:

- A **probabilistic inventory optimization** approach for setting safety stock and reorder points
- An **ABC/XYZ classification framework** to support differentiated inventory policies by product value and demand variability
- A **Random Forest regression model** to forecast unit-level demand

---

## Key Outcomes

| Metric | Result | Target / Benchmark |
|---|---|---|
| Forecast Accuracy (MAE) | ~2.93 units | — |
| Safety Stock Reduction | 83.8% | 15% (significantly exceeded) |
| Stockout Rate | 0% | Maintained alongside leaner inventory |
| Service Level | 96% | Operational mandate |
| Inventory Classification | ABC/XYZ implemented | Differentiated policy by segment |

---

## Methodology

The pipeline follows a five-stage analytical process:

| Stage | Description |
|---|---|
| **1. Data Integration** | Merge and clean sales transactions, inventory, product, and supplier master datasets |
| **2. Feature Engineering** | Construct time-series features (e.g., rolling averages, lag variables, seasonality indicators) |
| **3. Demand Forecasting** | Train a Random Forest model using a chronological 80/20 train-test split |
| **4. Inventory Policy Calculation** | Derive safety stock and reorder points using probabilistic formulas at Z = 1.75 (96% service level) |
| **5. Classification & Reporting** | Apply ABC/XYZ segmentation and generate a daily replenishment guide |

---

## Repository Structure

```
.
├── data/                          # Source datasets
│   ├── sales_transactions.csv
│   ├── inventory.csv
│   ├── product_master.csv
│   └── supplier_master.csv
├── notebooks/
│   └── Inventory_Optimization.ipynb   # Core analytical pipeline
├── models/
│   └── demand_forecast_model.pkl      # Serialized Random Forest model
├── docs/                          # Business reports, data definitions, workflow diagrams
└── README.md
```

---

## Tech Stack

| Category | Tools |
|---|---|
| Language | Python 3.10+ |
| Analysis & Modeling | Pandas, NumPy, Scikit-Learn, SciPy |
| Visualization | Matplotlib, Seaborn |

---

## Getting Started

### Prerequisites

- Python 3.10 or higher
- Required libraries: `pandas`, `numpy`, `matplotlib`, `scikit-learn`, `scipy`, `seaborn`

```bash
pip install pandas numpy matplotlib scikit-learn scipy seaborn
```

### Setup

1. Clone this repository.
2. Place all source CSV datasets into the `/data` directory (see [Repository Structure](#repository-structure) for expected filenames).
3. Open and run `/notebooks/Inventory_Optimization.ipynb`.

---

## Pipeline Workflow

Running the notebook end-to-end will automatically:

1. **Merge and clean** the sales, inventory, product, and supplier datasets.
2. **Engineer time-series features** for demand modeling.
3. **Train the forecasting model** (Random Forest) using a chronological 80/20 split to preserve temporal order.
4. **Calculate optimal safety stock and reorder points** via probabilistic formulas, using Z = 1.75 for a 96% service level.
5. **Classify SKUs** under the ABC/XYZ framework to enable differentiated inventory policies.
6. **Output** a daily replenishment guide and supporting visualizations to `/docs`.

---

## AI Usage Declaration

This project was developed with the assistance of AI tools (Google Gemini) for conceptual understanding and guidance. All code, analysis, and implementation were written, tested, and modified by the author.

---

## Conclusion

This policy fulfills the operational mandate to guarantee service levels while drastically reducing carrying costs. The resulting framework provides a daily replenishment guide that optimizes throughput and working capital across Supply Chain, Finance, and Operations teams.