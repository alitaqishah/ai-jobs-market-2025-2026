# 🤖 AI Jobs Market 2025–2026: EDA & Salary Prediction

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)
![Kaggle](https://img.shields.io/badge/Kaggle-Dataset-20BEFF?logo=kaggle&logoColor=white)

> **Exploratory Data Analysis + Machine Learning on 1,500 AI job postings across 14 countries (2025–2026) — with salary prediction using Random Forest & Gradient Boosting.**

---

## 📌 Project Overview & Motivation

The AI job market is evolving faster than any other sector. Yet job seekers, hiring managers, and researchers often lack a structured, data-driven view of what roles pay, what skills matter, and where opportunities are growing.

This project tackles that gap head-on by analyzing **1,500 real-world AI job postings** spanning **2025 and 2026**, across **14 countries**, **12 job categories**, and **multiple company sizes** — from early-stage startups to FAANG-level enterprises.

### 🎯 What This Project Covers

- **Exploratory Data Analysis (EDA)** — Salary distributions by role, experience, country, remote type, and company size
- **Skill Demand Analysis** — Top 20 most in-demand AI skills extracted from job postings
- **Salary Prediction (ML)** — Random Forest & Gradient Boosting models trained to predict annual salary
- **Feature Importance** — Understanding what truly drives AI compensation

### 💡 Why It Matters

Whether you're a data scientist benchmarking your salary, a recruiter understanding the market, or a researcher studying AI labor trends — this analysis offers actionable, visual, and quantifiable insights.

---

## 📂 Dataset Description

| Property | Details |
|---|---|
| **File** | `ai_jobs_market_2025_2026.csv` |
| **Rows** | 1,500 job postings |
| **Columns** | 25 features |
| **Coverage** | 2025 – 2026 |
| **Countries** | 14 |
| **Job Categories** | 12 (AI Engineering, Data Science, ML Operations, Research, etc.) |

### 🗂️ Feature Overview

| Feature | Description |
|---|---|
| `job_title` | Specific role title (e.g., LLM Engineer, AI Product Manager) |
| `job_category` | Broad category (AI Engineering, Data Science, Research, etc.) |
| `experience_level` | Entry / Mid / Senior / Lead |
| `years_of_experience` | Numeric years |
| `education_required` | Minimum education level |
| `annual_salary_usd` | Target variable — annual salary in USD |
| `salary_min_usd` / `salary_max_usd` | Salary band |
| `city` / `country` | Job location |
| `remote_work` | On-site / Hybrid / Remote |
| `company_size` | Startup → Big Tech (FAANG+) |
| `industry` | Sector of the hiring company |
| `required_skills` | Pipe-separated skill tags |
| `ai_salary_premium_pct` | % premium over non-AI roles |
| `demand_score` | Proprietary demand index |
| `demand_growth_yoy_pct` | YoY % growth in demand |
| `benefits_score_10` | Benefits quality score (0–10) |
| `is_senior` / `is_remote_friendly` / `is_llm_role` | Binary flags |
| `salary_tier` | Bucketed salary label |

---

## 📊 EDA Highlights

The notebook covers **6 core visualizations**:

1. **Top 15 Roles by Average Salary** — horizontal bar chart with color-coded tiers
2. **Salary by Experience & Company Size** — side-by-side box plots
3. **Salary by Country** — mean vs. median comparison across 14 countries
4. **Remote Work Analysis** — salary premium + distribution pie chart
5. **Role × Experience Heatmap** — salary matrix across all job titles
6. **Top 20 In-Demand Skills** — frequency analysis from raw job posting skill tags

---

## 🤖 Salary Prediction Model

Two models are trained and evaluated:

| Model | MAE | R² |
|---|---|---|
| Random Forest (200 estimators) | — | — |
| Gradient Boosting (200 estimators) | — | — |

> Run the notebook to populate model results with your environment.

**Features used for prediction:**
`job_title`, `experience_level`, `education_required`, `country`, `remote_work`, `company_size`, `industry`, `years_of_experience`, `demand_score`, `is_llm_role`, `is_senior`

---

## ⚙️ How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/ai-jobs-market-2025-2026.git
cd ai-jobs-market-2025-2026
```

### 2. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### 3. Launch the Notebook

```bash
jupyter notebook ai-jobs-market-2026-eda-salary-prediction.ipynb
```

> **Kaggle users:** The dataset path is pre-configured for `/kaggle/input/`. Update the `pd.read_csv()` path if running locally.

---

## 📁 Repository Structure

```
ai-jobs-market-2025-2026/
│
├── ai_jobs_market_2025_2026.csv               # Dataset
├── ai-jobs-market-2026-eda-salary-prediction.ipynb  # Main notebook
└── README.md                                  # This file
```

---

## 🔑 Key Insights (Spoiler)

- 💰 **Elite roles** (>$300k) include top LLM and AI Architecture positions
- 🌍 **USA leads** in average AI compensation by a significant margin
- 🏢 **FAANG+** companies pay substantially more than startups on average
- 🏠 **Remote roles** command a measurable salary premium over on-site equivalents
- 🤖 **LLM-specific roles** make up a growing share of total postings
- 📈 **Experience level** is the single strongest predictor in the salary model

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| `pandas` | Data loading & manipulation |
| `numpy` | Numerical operations |
| `matplotlib` / `seaborn` | Visualizations |
| `scikit-learn` | ML models, encoding, evaluation |

---

## 📜 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

---

## 🙋 Author

**Ali Taqi Shah**
- 📊 [Kaggle](https://www.kaggle.com/alitaqishah)
- 💼 [GitHub](https://github.com/your-username)

---

> ⭐ If this project helped you, consider giving it a star on GitHub!
