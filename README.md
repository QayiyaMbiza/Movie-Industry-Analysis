# 🎬 Movie Industry Analysis

### Identifying Factors Associated with Box Office Success

An end-to-end data analytics project investigating the factors associated with box office success using Python, SQL, SQLite, exploratory data analysis, and Power BI.

---

## 📌 Project Overview

The movie industry generates billions in revenue, yet large production budgets do not guarantee commercial success.

This project analyses historical movie data to investigate how production budget, genre, audience engagement, production company, time trends, and financial efficiency relate to box office performance.

The project follows an end-to-end analytics workflow beginning with raw data preparation and transformation in Python, followed by loading the cleaned data into SQLite, SQL-based analysis, exploratory data analysis, and interactive visualisation in Power BI.

The objective is not to predict future movie revenue or establish causal relationships, but to identify historical patterns and characteristics associated with stronger commercial performance.

---

## 🎯 Primary Research Question

> **Which factors are associated with box office success in the movie industry?**

### Supporting Research Questions

1. Is there a relationship between a movie's production budget and its box office revenue?
2. Which movie genres generate the highest average box office revenue?
3. Does a movie's popularity correlate with its financial success?
4. Which production companies have produced the highest-grossing movies?
5. How has movie revenue changed over time?
6. What characteristics do high-performing movies have in common?
7. Which movies generated the highest return relative to their production budgets?

---

## 📊 Dataset

The project uses `movies.csv`, a publicly available historical movie dataset containing:

- **7,668 movie records**
- **15 original variables**
- Movies spanning multiple decades
- Financial, production, audience, and descriptive information

### Key Variables

| Category | Variables |
|---|---|
| Financial | Budget, Gross |
| Audience | Score, Votes |
| Movie Characteristics | Genre, Runtime, Rating |
| Time | Year, Released |
| Production | Company, Director, Writer, Star |
| Other | Country, Name |

The dataset was selected because it contains both production inputs and financial outcomes, allowing movie performance to be investigated from multiple perspectives.

---

## 🛠️ Tools & Technologies

| Technology | Purpose |
|---|---|
| **Python** | Data cleaning, transformation, feature engineering and EDA |
| **Pandas** | Data manipulation and preprocessing |
| **NumPy** | Numerical analysis |
| **Matplotlib** | Data visualisation |
| **SQLite** | Relational data storage |
| **SQL** | Business analysis and aggregation |
| **DB Browser for SQLite** | Database inspection and query execution |
| **Jupyter Notebook** | Documented analytical workflow |
| **Power BI** | Interactive dashboard and business visualisation |
| **Git & GitHub** | Version control and project documentation |

---

## 🔄 Project Workflow

The project follows an end-to-end analytics pipeline:

Raw Movie Data  
↓  
Python Data Cleaning  
↓  
Data Transformation & Feature Engineering  
↓  
Cleaned Dataset  
↓  
SQLite Database  
↓  
SQL Analysis  
↓  
Python Exploratory Data Analysis  
↓  
Power BI Dashboard  
↓  
Business Insights & Recommendations

---

## 🧹 Data Engineering & ETL

### Extract

The raw movie dataset was imported into Python for inspection and preprocessing.

### Transform

The transformation stage included:

- Inspecting dataset structure and data types
- Investigating missing values
- Checking duplicate records
- Converting data types
- Standardising inconsistent values
- Cleaning release-date information
- Preparing numerical variables for analysis
- Validating the transformed dataset

Additional analytical features were created to support deeper analysis:

- **Profit** = Gross Revenue − Production Budget
- **ROI** = (Gross Revenue − Production Budget) / Production Budget
- Release month
- Release quarter
- Decade

### Load

The cleaned dataset was loaded into a SQLite database and stored in the `movies` table.

The database was then validated before SQL analysis was performed.

---

## 🗄️ SQL Analysis

SQL was used to investigate the major business questions in the project.

Analysis included:

- Database exploration
- Production budget vs. revenue
- Genre performance
- Audience popularity
- Production company performance
- Revenue trends over time
- High-performing movies
- Return on investment

The SQL stage allowed the cleaned dataset to be analysed using structured aggregation, filtering, ranking, and grouping operations before deeper exploratory analysis.

---

## 🔎 Exploratory Data Analysis

Python was used to explore the statistical characteristics of the dataset and investigate relationships between key variables.

The EDA included:

- Distribution analysis
- Descriptive statistics
- Correlation analysis
- Budget vs. revenue analysis
- Audience engagement analysis
- Genre comparisons
- Production company analysis
- Time trends
- Profitability analysis
- ROI analysis
- Outlier investigation

This stage provided statistical evidence that was later combined with SQL findings and Power BI visualisations.

---

## 📈 Power BI Dashboard

## 📊 Dashboard Preview

### Executive Overview

![Executive Overview](PowerBI/Screenshots/01_executive_overview.png)

### Financial Performance

![Financial Performance](PowerBI/Screenshots/02_financial_performance.png)

### Industry & Audience

![Industry and Audience](PowerBI/Screenshots/03_industry_audience.png)

### ROI & Outliers

![ROI and Outliers](PowerBI/Screenshots/04_roi_outliers.png)

The final dashboard translates the analysis into four business-focused pages.

### 1. Executive Overview

Provides a high-level summary of:

- Total movies
- Total box office revenue
- Average revenue
- Average production budget
- Average IMDb score
- Revenue trends over time
- Revenue by genre
- Leading production companies

### 2. Financial Performance

Examines:

- Most profitable movies
- Production budget vs. box office revenue
- Production budget vs. profit

### 3. Industry & Audience

Examines:

- IMDb score vs. revenue
- Audience votes vs. revenue
- Average IMDb score by genre
- Average box office revenue by genre

### 4. ROI & Outliers

Examines:

- Highest-ROI movies
- Production budget vs. ROI
- Profit vs. ROI
- Financial outliers and unusually efficient productions

---

## 🔑 Key Findings

### 1. Production Budget Has a Strong Relationship With Revenue

Production budget and gross revenue showed a strong positive correlation of approximately:

**r = 0.740**

Higher-budget movies generally demonstrated greater box office potential.

However, considerable variation remained among movies with similar budgets, showing that production spending alone does not guarantee success.

### 2. Animation Leads Average Revenue

Animation generated the highest **average box office revenue**, followed by:

**Family → Action → Adventure**

However, **Action** generated the greatest cumulative box office revenue.

This demonstrates the importance of distinguishing average performance from total market contribution.

### 3. Audience Reach Matters More Than Ratings Alone

Audience votes demonstrated a stronger relationship with box office revenue than IMDb score.

Highly rated movies were not necessarily the highest-grossing films.

Commercial performance therefore appears to depend more strongly on the scale of audience engagement than ratings alone.

### 4. Major Studios Dominate Historical Revenue

Warner Bros. generated the greatest cumulative revenue in the dataset.

Other major performers included:

- Universal Pictures
- Columbia Pictures
- Paramount Pictures
- Twentieth Century Fox

These rankings demonstrate strong historical commercial performance but should not be interpreted as proof that the production company itself causes movie success.

### 5. Box Office Revenue Increased Over Time

Nominal box office revenue generally increased across the historical period represented in the dataset, particularly from the late 1990s through the 2010s.

The analysis does not adjust historical revenue for inflation, meaning the trend represents nominal rather than inflation-adjusted growth.

### 6. There Is No Single Blockbuster Formula

High-performing films commonly combined:

- Significant production investment
- Strong audience engagement
- Commercially successful genres
- Major production infrastructure
- Broad market reach

However, no individual characteristic guaranteed blockbuster performance.

### 7. High Revenue Does Not Equal High Financial Efficiency

Some large productions generated enormous absolute profits while producing comparatively moderate ROI.

Meanwhile, smaller-budget movies were sometimes capable of generating exceptional returns relative to their production costs.

Therefore:

> **Blockbuster revenue ≠ maximum financial efficiency**

Gross revenue, profit, and ROI measure different forms of financial performance.

---

## 💼 Business Recommendations

The analysis suggests that movie investment decisions should not rely on a single indicator.

A stronger decision framework should consider:

> **Budget + Genre + Audience Potential + Production Capability + Expected Market Reach + Financial Efficiency**

Large production budgets may increase potential commercial scale, but they also increase financial exposure.

Studios and investors should therefore consider a portfolio approach combining:

- Large-scale productions targeting substantial absolute revenue and profit
- Smaller productions offering potentially stronger ROI
- Genres with demonstrated commercial performance
- Projects with strong audience-reach potential

Historical production-company performance can also provide evidence of commercial experience, but company rankings should be considered alongside production volume, budgets, profitability, and ROI.

---

## ⚠️ Limitations

Several limitations should be considered when interpreting the findings:

- Missing budget and gross values affect some financial analyses.
- Revenue values are not adjusted for inflation.
- Production budget does not represent total movie expenditure.
- Marketing and distribution costs are unavailable.
- Streaming and secondary revenue are not included.
- Franchise status is unavailable.
- Audience votes represent engagement rather than direct audience size.
- A single production-company field simplifies movies involving multiple companies.
- Historical associations do not establish causation.

ROI should therefore be interpreted as a simplified production-budget-based measure rather than complete investment profitability.

---

## 📁 Repository Structure

```text
movie-industry-analysis/
│
├── Data/
│   ├── Raw/
│   └── Clean/
│
├── DB/
│   └── movie_industry.db
│
├── Notebooks/
│   └── ...
│
├── SQL/
│   ├── 01_database_exploration.sql
│   ├── 02_budget_vs_revenue.sql
│   ├── 03_genre_analysis.sql
│   ├── 04_popularity_analysis.sql
│   ├── 05_production_companies.sql
│   ├── 06_time_trends.sql
│   ├── 07_blockbusters.sql
│   └── 08_roi.sql
│
├── README.md
└── ...