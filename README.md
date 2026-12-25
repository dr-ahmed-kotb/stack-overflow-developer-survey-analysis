# Stack Overflow Developer Survey Analysis & Technology Trends

![Python](https://img.shields.io/badge/Python-3.13.5-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.3.1-150458?logo=pandas&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite&logoColor=white)
![Cognos](https://img.shields.io/badge/IBM%20Cognos-Analytics-054ADA?logo=ibm&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

**Author:** Dr. Ahmed Mostafa Kotb Tolba  
**Program:** IBM Data Analyst Capstone Project  
**Domain:** Technology Market Intelligence, Developer Demographics & Compensation Benchmarking  

---

## Executive Summary

This repository hosts a complete, end-to-end data analytics project examining global software developer demographics, compensation benchmarks, hiring demand, and current versus emerging technology trends. Integrating the **Stack Overflow Developer Survey** (**65,437 unique respondents across 185 countries**), **27,005 job postings** from the IBM Skills Network Jobs API, and scraped programming language salary benchmarks, the project spans every stage of the analytics lifecycle:

1. **Data Collection & Wrangling:** API ingestion, web scraping, deduplication, imputation, outlier treatment, and feature engineering (`65,437 × 124` features).
2. **Database & Statistical Analysis:** SQLite database integration, hypothesis testing, correlation analysis, and high-resolution (300 DPI) static visualizations.
3. **Business Intelligence Dashboard:** A 3-tab, 12-visual **IBM Cognos Analytics** dashboard built on 9 normalized CSV datasets.

> *For the full technical narrative, exact statistical methodologies, code execution, and complete analytical findings, see the main notebook: [`notebooks/capstone_project.ipynb`](notebooks/capstone_project.ipynb).*

---

## Key Analytical Findings

### 1. Technology Shift & Emerging Momentum (H1 Confirmed)
* **Dominant Core:** **JavaScript** (`37,492` mentions) leads current adoption ahead of **HTML/CSS** (`31,816`), **Python** (`30,719`), and **SQL** (`30,682`), while **PostgreSQL** leads both current (`25,536`) and desired (`24,005`) databases alongside **AWS**, **Microsoft Azure**, **Google Cloud**, **React**, and **Node.js**.
* **Future Shift:** **Python** overtakes JavaScript in future demand (`25,047` vs. `23,774`; **`81.5%`** vs. **`63.4%`** retention), and **TypeScript** achieves the strongest retention among established web languages (**`87.4%`**).
* **High-Growth Emerging Stack:** **Rust** (`228.0%`, `+9,673` net demand), **Go** (`170.8%`, `+5,734`), and **Kotlin** (`130.3%`, `+1,714`) record net-positive desired-to-current ratios exceeding 100%, contrasting with steeper declines in **PowerShell** (`51.5%`), **PHP** (`52.5%`), and **Java** (`58.5%`).

### 2. Compensation Skewness & Regional Benchmarks (H2 Confirmed)
* **Observed Salaries (`n = 23,437`):** Exhibits severe right-skewness (raw mean **`$86,158.93`** vs. median **`$65,000.00`**; max **`$16.26M`**).
* **IQR-Filtered Benchmark:** Applying a `1.5 × IQR` fence (upper bound **`$220,932`**) retains `22,458` records (`95.8%`) and stabilizes the benchmark at a median of **`$63,694.00`** (mean **`$71,344.07`**, SD **`$51,272.40`**).
* **Geographic Pay Gap:** Nearly eight-fold median gap led by the **United States (`$130,000`)**, **Canada (`$83,597`)**, and **UK (`$82,802`)** versus **Ukraine (`$26,033`)**, **Brazil (`$23,311`)**, and **India (`$16,749`)**.

### 3. Experience, Pay & Satisfaction Dynamics (H3 Partially Confirmed)
* **Hybrid Dominance:** **Hybrid work** is the primary global arrangement (`51.4%`), ahead of **fully remote** (`31.8%`) and **in-person** (`16.7%`) across a predominantly early-to-mid-career (`80.8%` aged `18–44`) workforce.
* **Experience vs. Satisfaction:** Work experience strongly tracks coding years (`r = 0.93`) and moderately drives pay (`r = 0.41`), while **job satisfaction (`JobSat`, median `7.0/10`)** remains largely decoupled from age (`r = 0.07`), tenure (`r = 0.10`), and annual pay (`r = -0.06`).

---

## Interactive Dashboard (IBM Cognos Analytics)

Because IBM Cognos Analytics Cloud academic instances restrict public anonymous URL sharing, the complete 3-tab, 12-visual dashboard is exported as both a full Landscape PDF and high-resolution screenshots below.

> **[Download / View Full 3-Tab Dashboard PDF](assets/dashboard/ibm_cognos_dashboard_full.pdf)**

### Tab 1: Current Technology Usage
![Current Technology Usage](assets/dashboard/tab1_current_tech_usage.png)

### Tab 2: Future Technology Trends
![Future Technology Trends](assets/dashboard/tab2_future_tech_trends.png)

### Tab 3: Developer Demographics
![Developer Demographics](assets/dashboard/tab3_demographics.png)

---

## Repository Structure

```text
stack-overflow-developer-survey-analysis/
├── assets/
│   ├── charts/                  # 300 DPI static visualizations exported from Python
│   └── dashboard/               # IBM Cognos Analytics dashboard PDF & tab screenshots
│       ├── ibm_cognos_dashboard_full.pdf
│       ├── tab1_current_tech_usage.png
│       ├── tab2_future_tech_trends.png
│       └── tab3_demographics.png
├── data/
│   ├── dashboard/               # 9 normalized, tidy CSV files for BI ingestion
│   ├── processed/               # Aggregated job postings & scraped salary benchmarks
│   └── raw/                     # Raw Jobs API snapshot (jobs.json)
├── notebooks/
│   └── capstone_project.ipynb   # Full end-to-end analysis pipeline (Phases 1–6)
├── .gitignore                   # Excludes large (>100MB) local datasets & cache
├── requirements.txt             # Python package dependencies
└── README.md                    # Project documentation
```

> **Note on Large Data Files:** Per GitHub's 100 MB file-size limit, `survey_data_with_duplicate.csv` (147.7 MB), `survey_data_cleaned.csv` (154.5 MB), and `survey_data.sqlite` (206.8 MB) are excluded via `.gitignore` and can be reproduced locally by running `notebooks/capstone_project.ipynb`.

---

## How to Reproduce Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/dr-ahmed-kotb/stack-overflow-developer-survey-analysis.git
   cd stack-overflow-developer-survey-analysis
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Jupyter Notebook:**
   ```bash
   jupyter notebook notebooks/capstone_project.ipynb
   ```
   Execute all cells sequentially (`Restart & Run All`) to reproduce data collection, wrangling, SQLite integration, and all 300 DPI visualizations.

---

## Strategic Recommendations

1. **Anchor Upskilling in High-Retention & Emerging Stacks:** Prioritize **Python, TypeScript, PostgreSQL, and cloud-native platforms** (`AWS`, `Azure`, `Google Cloud`), while piloting **Rust** and **Go** for scalable backend engineering teams.
2. **Benchmark Compensation with IQR-Filtered Regional Medians:** Avoid global arithmetic means when budgeting offers across remote-first markets.
3. **Invest Beyond Base Pay for Retention:** Pair competitive compensation with hybrid flexibility, modern tooling, and structured career growth past year 3.