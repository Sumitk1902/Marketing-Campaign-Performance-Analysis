# 📊 Marketing Campaign Performance Analysis

<p align="center">
  <strong>Transforming Marketing Data into Actionable Business Intelligence</strong>
  <br>
  An End-to-End Python Analytics & Machine Learning Project
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" />
  <img src="https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-F7931E?logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/Project-Completed-success" />
</p>

**Author:** Sumit Kolhe  
**Domain:** Marketing Analytics | Business Intelligence | Data Science  
**Project Type:** Exploratory Data Analysis | Predictive Analytics | Machine Learning

---

# 01. Project Overview

Marketing performance is more than impressions, clicks, and advertising expenditure. Understanding which campaigns generate qualified leads, convert customers, and produce meaningful revenue is essential for making informed business decisions.

This project presents an end-to-end Marketing Campaign Performance Analysis using Python.

The analysis combines campaign information, lead records, and customer revenue data to evaluate marketing effectiveness across different channels and campaign objectives.

It explores key performance indicators, identifies high-performing campaigns, examines customer acquisition patterns, and implements a machine learning classification model to investigate lead conversion.

The ultimate objective is to transform raw marketing datasets into measurable insights that can support better campaign evaluation and marketing decisions.

### Business Questions

- Which marketing channels generate the highest number of leads?
- Which channels demonstrate stronger conversion performance?
- Which campaigns achieve the highest Return on Ad Spend?
- How efficiently are marketing budgets being utilized?
- What is the relationship between advertising expenditure and attributed revenue?
- How does lead generation change over time?
- Does lead score provide useful information about conversion outcomes?
- Can machine learning help predict lead conversion?

---

# 02. Project Objectives

The major objectives of this project are:

1. Perform data inspection and data quality analysis.
2. Clean and prepare campaign, lead, and customer datasets.
3. Calculate important marketing performance indicators.
4. Analyze marketing channels and campaign effectiveness.
5. Evaluate campaign expenditure against attributed revenue.
6. Identify high-performing campaigns using ROAS.
7. Analyze customer revenue across geographical regions.
8. Investigate lead conversion patterns.
9. Develop a machine learning classification model.
10. Generate actionable business insights and recommendations.

---

# 03. Dataset Description

The project uses three interconnected datasets.

| Dataset | Description |
|---|---|
| `campaigns.csv` | Marketing campaign information, channels, objectives, budgets, impressions, clicks and costs |
| `leads.csv` | Lead information, sources, lead scores, estimated values and conversion statuses |
| `customers.csv` | Customer information, geographical regions and attributed revenue |

### Dataset Overview

| Dataset | Records |
|---|---:|
| Campaigns | 24 |
| Leads | 3,000 |
| Converted Leads | 538 |

**Dataset disclosure:** The datasets used in this project are synthetic and illustrative. They are not confidential client records or verified real-world marketing transactions.

---

# 04. Repository Structure

```text
Marketing-Campaign-Performance-Analysis/
│
├── data/
│   ├── campaigns.csv
│   ├── customers.csv
│   └── leads.csv
│
├── outputs/
│   ├── visualizations/
│   │   ├── 01_campaigns_by_channel.png
│   │   ├── 02_leads_by_channel.png
│   │   ├── 03_lead_funnel.png
│   │   ├── 04_ctr_by_channel.png
│   │   ├── 05_conversion_by_channel.png
│   │   ├── 06_spend_vs_revenue.png
│   │   ├── 07_top_campaign_roas.png
│   │   ├── 08_monthly_leads.png
│   │   ├── 09_lead_score_by_status.png
│   │   ├── 10_revenue_by_region.png
│   │   ├── 11_revenue_by_objective.png
│   │   ├── 12_campaign_correlation_heatmap.png
│   │   └── 13_conversion_confusion_matrix.png
│   │
│   ├── business_insights.txt
│   ├── campaign_performance_metrics.csv
│   └── campaign_ranking.csv
│
├── Marketing_Campaign_Performance_Analysis.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

---

# 05. Technology Stack

| Technology | Application |
|---|---|
| Python | Core programming and analysis |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computing |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning and model evaluation |
| Jupyter Notebook | Interactive development |

---

# 06. Key Performance Indicators

The project calculates several important marketing metrics.

| KPI | Formula | Purpose |
|---|---|---|
| CTR | Clicks / Impressions × 100 | Measures click engagement |
| CPC | Campaign Cost / Clicks | Measures cost per click |
| CPL | Campaign Cost / Leads | Measures lead acquisition cost |
| Conversion Rate | Converted Leads / Total Leads × 100 | Measures lead conversion |
| ROAS | Attributed Revenue / Campaign Cost | Measures advertising return |

These metrics provide a more complete picture of marketing effectiveness.

For example, a campaign generating a large number of leads is not necessarily successful if those leads have low conversion rates or high acquisition costs.

---

# 07. Exploratory Data Analysis & Visualizations

The following visualizations were generated using the project's actual datasets.

## 7.1 Campaign Distribution by Marketing Channel

Analyzes how the 24 campaigns are distributed across different marketing channels.

![Campaign Distribution by Channel](outputs/visualizations/01_campaigns_by_channel.png)

## 7.2 Lead Generation by Channel

Compares the number of leads generated by each marketing channel.

This helps identify which channels contribute the largest share of lead acquisition.

![Leads by Channel](outputs/visualizations/02_leads_by_channel.png)

## 7.3 Lead Status Funnel Analysis

Examines the distribution of leads across different stages of the lead pipeline.

The analysis includes:

- New
- Contacted
- Qualified
- Converted
- Lost

![Lead Funnel](outputs/visualizations/03_lead_funnel.png)

## 7.4 Click-Through Rate Analysis

Compares average Click-Through Rate across marketing channels.

This analysis helps evaluate how effectively campaigns convert impressions into clicks.

![CTR by Channel](outputs/visualizations/04_ctr_by_channel.png)

## 7.5 Conversion Rate by Channel

Examines average lead conversion performance across marketing channels.

This helps distinguish channels that generate leads from channels that generate converted leads.

![Conversion Rate by Channel](outputs/visualizations/05_conversion_by_channel.png)

## 7.6 Marketing Spend vs Attributed Revenue

Investigates the relationship between campaign expenditure and attributed customer revenue.

The visualization helps explore whether higher campaign expenditure is associated with higher attributed revenue.

![Marketing Spend vs Revenue](outputs/visualizations/06_spend_vs_revenue.png)

## 7.7 Top Campaigns by Return on Ad Spend

Ranks campaigns according to Return on Ad Spend.

ROAS is calculated as:

**ROAS = Attributed Revenue / Campaign Cost**

A higher ROAS indicates more attributed revenue relative to campaign expenditure.

![Top Campaign ROAS](outputs/visualizations/07_top_campaign_roas.png)

## 7.8 Monthly Lead Generation Trend

Analyzes lead generation across different months.

This helps identify changes in lead acquisition patterns over the observation period.

![Monthly Leads](outputs/visualizations/08_monthly_leads.png)

## 7.9 Lead Score Distribution by Status

Examines how lead scores vary across different lead statuses.

This analysis helps investigate whether lead scores contain useful information about conversion outcomes.

![Lead Score Distribution](outputs/visualizations/09_lead_score_by_status.png)

## 7.10 Customer Revenue by Region

Compares attributed customer revenue across geographical regions.

This helps identify regions contributing the highest revenue in the sample.

![Revenue by Region](outputs/visualizations/10_revenue_by_region.png)

## 7.11 Revenue by Campaign Objective

Evaluates attributed revenue across different marketing campaign objectives.

This helps explore how campaign objectives relate to revenue generation.

![Revenue by Objective](outputs/visualizations/11_revenue_by_objective.png)

## 7.12 Campaign Performance Correlation Heatmap

Uses correlation analysis to investigate relationships between numerical campaign metrics.

This visualization helps explore relationships between campaign expenditure, impressions, clicks, leads, conversions, and revenue.

![Campaign Correlation Heatmap](outputs/visualizations/12_campaign_correlation_heatmap.png)

---

# 08. Machine Learning: Lead Conversion Prediction

The project extends beyond descriptive analytics by implementing a classification model to investigate lead conversion.

### Problem Statement

Can available lead attributes help predict whether a lead will convert into a customer?

### Selected Features

- Lead Source
- Lead Score
- Estimated Value

### Target Variable

`Converted`

The target identifies whether a lead has converted.

### Machine Learning Workflow

1. Select relevant lead features.
2. Create the binary conversion target.
3. Separate input variables and target variable.
4. Split the dataset into training and testing sets.
5. Apply numerical preprocessing.
6. Apply categorical encoding.
7. Train a Random Forest Classifier.
8. Evaluate classification performance.

### Model Evaluation

The project uses classification evaluation methods, including:

- Confusion Matrix
- Classification Report
- Precision
- Recall
- F1-Score
- ROC-AUC

### Confusion Matrix

The confusion matrix visualizes the classification outcomes of the lead conversion model.

![Lead Conversion Confusion Matrix](outputs/visualizations/13_conversion_confusion_matrix.png)

The model is an analytical demonstration using synthetic data and should not be considered a production-ready lead scoring system.

---

# 09. Key Business Findings

The following findings were generated from the included datasets.

| Business Metric | Result |
|---|---:|
| Total Campaigns | 24 |
| Total Leads | 3,000 |
| Converted Leads | 538 |
| Overall Conversion Rate | 17.93% |
| Total Campaign Cost | 443,727.72 |
| Attributed Customer Revenue | 3,623,732.26 |
| Overall ROAS | 8.17x |
| Highest ROAS Campaign | Campaign 09 |
| Campaign 09 ROAS | 39.22x |
| Highest Revenue Channel | Social Media |

### Important Observations

**1. Lead Conversion**

Out of 3,000 leads, 538 were recorded as converted, producing an overall conversion rate of 17.93%.

**2. Campaign Efficiency**

Campaign 09 achieved the highest ROAS in the sample, at 39.22x.

**3. Channel Performance**

Social Media contributed the highest attributed customer revenue among the analyzed channels.

**4. Marketing Return**

The overall calculated ROAS was 8.17x based on the supplied campaign expenditure and attributed revenue fields.

These findings are specific to the synthetic dataset and should not be interpreted as actual business results.

---

# 10. Business Recommendations

Based on the analytical findings, the following actions are worth investigating:

1. Evaluate channels using conversion rate, CPL, and ROAS together.
2. Investigate high-performing campaigns to understand their performance drivers.
3. Review campaigns generating substantial lead volume but weaker conversion outcomes.
4. Prioritize qualified leads for appropriate sales follow-up.
5. Monitor campaign expenditure against attributed revenue.
6. Use lead scoring as an additional input for lead prioritization, subject to model validation.
7. Track performance over time to identify changes in marketing effectiveness.

---

# 11. Generated Project Outputs

The project automatically generates useful analytical artifacts.

| Output | Description |
|---|---|
| `business_insights.txt` | Summary of key business findings |
| `campaign_performance_metrics.csv` | Calculated campaign performance metrics |
| `campaign_ranking.csv` | Campaign ranking based on ROAS |
| `visualizations/` | 13 generated analytical visualizations |

These outputs make the analysis easier to review and reuse.

---

# 12. Installation & Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/Sumitk1902/Marketing-Campaign-Performance-Analysis.git
```

### Step 2: Navigate to the Project

```bash
cd Marketing-Campaign-Performance-Analysis
```

### Step 3: Create a Virtual Environment

```bash
python -m venv .venv
```

### Step 4: Activate the Environment

**Windows:**

```bash
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

### Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
Marketing_Campaign_Performance_Analysis.ipynb
```

Execute the notebook cells sequentially.

---

# 13. Project Workflow

```text
             RAW DATASETS
                   |
                   ▼
             DATA LOADING
                   |
                   ▼
            DATA INSPECTION
                   |
                   ▼
             DATA CLEANING
                   |
                   ▼
          CAMPAIGN KPI CREATION
                   |
                   ▼
       EXPLORATORY DATA ANALYSIS
                   |
                   ▼
        MARKETING PERFORMANCE
                ANALYSIS
                   |
                   ▼
          CAMPAIGN RANKING
                   |
                   ▼
        LEAD CONVERSION MODEL
                   |
                   ▼
          MODEL EVALUATION
                   |
                   ▼
         BUSINESS INSIGHTS
                   |
                   ▼
         RECOMMENDATIONS
```

---

# 14. Limitations

- The datasets are synthetic and illustrative.
- Attributed revenue does not necessarily represent incremental revenue caused by advertising.
- ROAS depends on the supplied campaign-cost and revenue attribution fields.
- Model performance on synthetic data may not generalize to real marketing environments.
- Correlation does not establish causation.
- Business recommendations require validation against real operational data before implementation.

---

# 15. Author

## Sumit Kolhe

**Data Analytics | Python | SQL | Power BI | Machine Learning**

This project demonstrates practical skills in:

- Data Cleaning and Preprocessing
- Exploratory Data Analysis
- Business KPI Development
- Marketing Performance Analysis
- Data Visualization
- Predictive Modelling
- Machine Learning Evaluation
- Business Insight Generation

**GitHub Profile:**  
https://github.com/Sumitk1902

---

<p align="center">
  <strong>DATA → INSIGHTS → INTELLIGENCE → DECISIONS</strong>
  <br><br>
  <sub>Marketing Campaign Performance Analysis | Developed by Sumit Kolhe</sub>
</p>
