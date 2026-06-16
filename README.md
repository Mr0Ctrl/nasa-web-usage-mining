 Web Usage Mining on NASA Kennedy Space Center Server Logs (July-August 1995)

## Project Overview

This project applies Web Usage Mining (WUM) techniques to analyze the NASA Kennedy Space Center web server access logs from July and August 1995. Over 3.4 million HTTP requests are processed to extract meaningful user behavior patterns, session durations, and navigation paths.

### Objectives

- Extract structured behavioral data from raw web server logs
- Identify and remove automated bot traffic (crawlers, scanners)
- Reconstruct individual user sessions (sessionization)
- Analyze page dwell times, session depths, and engagement metrics

### Dataset Statistics

| Feature | Value |
|---------|-------|
| Source | NASA Kennedy Space Center |
| Period | July - August 1995 |
| Raw Requests | 3,453,002 |
| After Filtering | 971,699 |
| Unique Sessions | 265,432 |
| Clean Multi-Visit Sessions | 156,431 |

## Project Structure

```
nasa-web-usage-mining/
├── data/
│   ├── raw/                          # Raw log files
│   │   ├── NASA_access_log_Jul95/
│   │   └── NASA_access_log_Aug95/
│   └── processed/                    # Processed datasets
│       └── nasa_access_logs_combined.csv
├── notebooks/
│   └── Phase1.ipynb                  # Preprocessing notebook
├── src/                              # Source code (to be added)
│   ├── preprocessing/
│   │   ├── parser.py                 # Log parsing
│   │   ├── cleaner.py                # Data cleaning
│   │   └── sessionizer.py            # Session reconstruction
│   ├── models/
│   │   └── regression.py             # Regression analysis
│   └── utils/
│       └── helpers.py                # Helper functions
├── outputs/
│   ├── figures/                      # Generated figures
│   └── tables/                       # Result tables
├── reports/                          # PDF reports
├── tests/                            # Unit tests
├── requirements.txt                  # Python dependencies
├── .gitignore                        # Git ignore rules
├── LICENSE                           # MIT License
└── README.md                         # Documentation
```

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/username/nasa-web-usage-mining.git
cd nasa-web-usage-mining
```

### 2. Create Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate  # Linux/Mac
# venv\Scripts\activate   # Windows
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook notebooks/Phase1.ipynb
```

## Analysis Pipeline

### Phase 1: Preprocessing & Cleaning

| Step | Description |
|------|-------------|
| Log Parsing | Regex-based extraction from Common Log Format (CLF) |
| Data Filtering | Remove multimedia assets (.gif, .jpg, .mpg, etc.) |
| De-spidering | Heuristic-based bot detection (4 rules) |
| Sessionization | 30-minute inactivity timeout heuristic |
| Duration Imputation | Median-based last page estimation |

### Phase 2: Exploratory Data Analysis (EDA)

| Metric | Value |
|--------|-------|
| Median Session Duration | 210.00 seconds |
| Mean Session Duration | 523.80 seconds |
| Median Page Dwell Time | 67.67 seconds |
| Mean Page Dwell Time | 139.94 seconds |
| Median Page Depth | 4.0 pages |
| Mean Page Depth | 5.51 pages |

### Regression Analysis

```
Session Duration = 81.51 * (Page Count) + 50.92
R-squared = 0.3101
```

## Key Findings

1. Bot Traffic Detected: 14.09% (159,418 requests)
2. Single-Visit Sessions: 40.99% (108,790 sessions)
3. Most Popular Page: /ksc.html (76,252 visits)
4. Top Traffic Source: .com domains (243,465 requests)
5. Content vs Navigation: Users spend ~2x more time on content pages

## Technologies Used

| Category | Technologies |
|----------|--------------|
| Data Processing | Pandas, NumPy |
| Regex | Python re module |
| DateTime | pytz, datetime |
| Machine Learning | scikit-learn (Linear Regression) |
| Visualization | Matplotlib, Seaborn |
| Notebook | Jupyter |

## Results Summary

The 12 key metrics analyzed in this study:

1. Top 20 Most Frequent Hosts
2. Top 7 Domain Extensions
3. Hourly Distribution of Session Durations
4. Top 10 Most Active Visitors
5. Frequency of Low-Volume Visitors
6. Top 10 Most Visited Pages
7. Top 10 Most Visited Directories
8. Top 10 Page Extensions (File Types)
9. Top 10 Most Frequent Entry Pages
10. Top 10 Most Frequent Exit Pages
11. Top 10 Most Visited Single-Access Pages
12. Session Duration Bins

## Acknowledgments
- Web Mining Course (2025/2026) - University of Jaén
- Web Usage Mining: NASA Log Analysis (2026)
- NASA Kennedy Space Center Server Logs (1995)
- Cooley, R., Mobasher, B., & Srivastava, J. (1999). Data Preparation for Mining World Wide Web Browsing Patterns.

## License
Licensed under the MIT License