# Indian Startup Funding Analysis (2015–2020)

An exploratory data analysis (EDA) of over 3,000 startup funding deals in India between January 2015 and January 2020. This project cleans, standardizes, and analyzes investment data to uncover key trends across startup hubs, industry verticals, funding stages, and deal sizes.

## Key Findings
* **Highly Skewed Deal Sizes:** Across 2,065 disclosed deals totaling **$38.0B**, the median deal size is **$1.7M** while the mean is **$18.4M** (skewness: `22.14`), driven by mega-rounds such as Flipkart ($2.5B) and Paytm ($1.4B).
* **Geographic Dominance:** **Bengaluru** leads in both deal volume (841 deals) and total capital raised (**$18.5B**), followed by **Mumbai** ($4.9B) and **Gurugram** ($3.9B).
* **Sector Dynamics:** **Consumer Internet** accounts for the highest number of deals, whereas **E-Commerce** captures the largest share of total capital deployed.
* **Funding Stage Progression:** **Seed/Angel** rounds represent the majority of transaction volume, while **Private Equity** and late-stage rounds drive overall capital volume.

## Data Cleaning & Preprocessing
Real-world startup funding records contain heavy formatting inconsistencies. The cleaning pipeline in the notebook addresses:
1. **Currency & Numerical Parsing:** Converted Indian comma-separated currency strings (e.g., `20,00,00,000`) and non-numeric placeholders (`Undisclosed`, `N/A`) into standardized numeric USD values.
2. **Location Standardization:** Consolidated duplicate city names (e.g., `Bangalore` → `Bengaluru`, `Gurgaon` → `Gurugram`, `New Delhi` / `Delhi` → `Delhi NCR`).
3. **Taxonomy Mapping:** Grouped 821 fragmented industry vertical labels into 17 core sectors and consolidated 55 raw investment types into 12 standardized funding stages.
4. **Date Parsing & Deduplication:** Standardized mixed date formats (`DD/MM/YYYY`, `DD.MM.YYYY`), extracted year/month features, and removed exact duplicate entries.

## Tech Stack
* **Python 3**
* **Pandas & NumPy** — Data cleaning, transformation, and statistical aggregation
* **Matplotlib & Seaborn** — Data visualization and distribution analysis
* **Jupyter Notebook** — Interactive analysis and documentation

## Repository Structure
```text
indian-startup-funding-eda/
├── data/
│   └── startup_funding.csv        # Raw dataset (Kaggle)
├── notebooks/
│   └── startup_funding_eda.ipynb  # Full cleaning and EDA notebook
├── requirements.txt
└── README.md
