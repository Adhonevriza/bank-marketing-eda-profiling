# Bank Marketing (bank-full) — Exploratory Data Analysis & Customer Profiling

> **Academic Note:** This repository contains an individual university coursework assignment completed at the Department of Statistics, Institut Teknologi Sepuluh Nopember (ITS). It focuses purely on data cleaning, descriptive statistics, and exploratory visualization (no predictive modeling).

## Overview
This project explores the **Bank Marketing (`bank-full`)** dataset to profile customer demographics, financial commitments, and marketing contact channels from Portuguese banking phone-call campaigns.

## Data Cleaning & Preprocessing
Starting from **45,211 records × 17 features**:
- **Dropped `poutcome` column:** Contained 36,959 `"unknown"` entries (81.7%).
- **Dropped `"unknown"` rows in minor fields:** `job` (288 rows, <1%) and `education` (1,857 rows, 4.1%).
- **Retained `"unknown"` in `contact`:** 13,020 raw records (28.8% raw; 28.44% after row cleaning) preserved to surface data-collection gaps.
- **Final clean dataset:** **43,193 records × 16 features**.

## Key Exploratory Findings
- **Age:** Mean **40.7 years**, median **39 years** (range 18–95).
- **Balance:** Highly dispersed with SD **3,042** and minimum **−8,019**.
- **Marital Status:** Married **60.07%**, single **28.29%**, divorced **11.64%**.
- **Education:** Secondary **53.55%**, tertiary **30.70%**, primary **15.74%**.
- **Top Occupations:** Blue-collar **21.48%**, management **21.34%**, retired **4.97%**.
- **Loans:** Housing loan **56.24% yes / 43.76% no**; personal loan **16.45% yes / 83.55% no**.
- **Contact Channel:** Cellular **65.32%**, unknown **28.44%**. Within the tertiary group, cellular accounts for **23.19%** of all records versus **1.45%** for telephone.

## Limitations
- Scope is restricted to descriptive analysis and visual profiling; hypothesis testing, clustering, and term-deposit subscription prediction are left for future work.
- Retained `"unknown"` values in `contact` indicate potential logging gaps during early campaign data capture.

## Repository Structure
```text
bank-marketing-eda-profiling/
├── notebooks/
│   └── bank_marketing_eda.ipynb
├── slides/
│   └── bank_marketing_eda_slides.pdf
└── README.md
```

## Data Availability
The raw dataset (`bank-full.xlsx` / `bank-full.csv`) is **not committed** to this repository. Download the original public dataset directly from the [UCI Machine Learning Repository — Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing) (Moro, Rita, & Cortez, 2014; DOI: `10.24432/C5K306`).

## Author

**Evriza Ramadhan Maulana**  
Statistics Undergraduate, Institut Teknologi Sepuluh Nopember (ITS)  
[GitHub](https://github.com/Adhonevriza) · [LinkedIn](https://www.linkedin.com/in/evriza-ramadhan-maulana)
