# 🛍️ Customer Sentiment & Product Insight Analysis
### End-to-end project using Python (Pandas) and Power BI

> I cleaned and analysed e-commerce clothing reviews in Python, then built an interactive Power BI dashboard to show customer sentiment, ratings and product-level recommendation trends.

![Dashboard Preview](images/dashboard_preview.png)

---

## 📌 Table of Contents
1. [Project Overview](#-project-overview)
2. [Business Questions](#-business-questions)
3. [Tools & Technologies](#-tools--technologies)
4. [Workflow](#-workflow)
5. [Data Cleaning & Preparation](#-data-cleaning--preparation-python)
6. [Analysis](#-analysis-python)
7. [Power BI Dashboard](#-power-bi-dashboard)
8. [Key Insights](#-key-insights)
9. [Project Structure](#-project-structure)
10. [What I Learned](#-what-i-learned)
11. [Future Improvements](#-future-improvements)
12. [Contact](#-contact)

---

## 📖 Project Overview

Online stores receive thousands of customer reviews, but reading them one by one is not practical. In this project I took a raw clothing-review dataset and turned it into something a business team could actually use.

I split the work into two parts:

- **Python (Pandas):** cleaning the data, grouping customers into age groups, and running summary analysis.
- **Power BI:** an interactive dashboard on top of the cleaned data, with KPIs, charts and filters.

This is one of my first complete projects. I wanted to practise the full flow of a data analyst's job, from raw file to final dashboard.

---

## ❓ Business Questions

- How do customers feel overall about the products (positive, neutral or negative)?
- Which product classes get the most reviews?
- Which age groups review the most?
- How are ratings distributed?
- Which product classes have the highest recommendation rate?
- How different are ratings and recommendation rates for negative reviews compared to positive ones?

---

## 🧰 Tools & Technologies

| Category | Tools |
|---|---|
| Language | Python 3 |
| Libraries | Pandas |
| Visualisation | Power BI Desktop |
| Data Format | CSV |
| Environment | Jupyter Notebook / VS Code |
| Version Control | Git & GitHub |

---

## 🔄 Workflow

```
Raw Dataset (CSV)
      ↓
Import with Pandas
      ↓
Data Cleaning
      ↓
Age Group Binning
      ↓
Groupby + Crosstab Analysis
      ↓
Export Clean Data + Analysis to CSV
      ↓
Load into Power BI
      ↓
Interactive Dashboard
```

---

## 🧹 Data Cleaning & Preparation (Python)

1. **Imported the dataset using Pandas** and inspected its structure with `.head()`, `.info()` and `.describe()`.
2. **Cleaned the data:**
   - Checked for and handled missing values
   - Removed duplicate records
   - Fixed data types and column names where needed
3. **Used `groupby()`** to check the data was consistent at category level.
4. **Created age bins** with `pd.cut()` to convert the continuous age column into readable age groups:

   `<18` · `18-25` · `26-35` · `36-45` · `46-55` · `56-65` · `65+`

5. **Created a sentiment column** (Positive / Neutral / Negative) based on customer ratings.

```python
# Example: creating age groups
bins = [0, 18, 25, 35, 45, 55, 65, 100]
labels = ['<18', '18-25', '26-35', '36-45', '46-55', '56-65', '65+']
df['Age_group'] = pd.cut(df['Age'], bins=bins, labels=labels)
```

---

## 📊 Analysis (Python)

I used `groupby()` and `pd.crosstab()` to answer the questions above. The analysis covers:

- Review count by age group and product class
- Average rating (mean) by product class and age group
- Total helpful votes (sum) by class
- Recommendation rate by class
- Sentiment distribution across age groups

```python
# Crosstab of age group vs sentiment
pd.crosstab(df['Age_group'], df['Sentiment'])

# Groupby summary
df.groupby('Class Name').agg(
    total_reviews=('Rating', 'count'),
    avg_rating=('Rating', 'mean'),
    helpful_votes=('Positive Feedback Count', 'sum'),
    recommend_rate=('Recommended IND', 'mean')
)
```

Both the **cleaned dataset** and the **analysis tables** were saved as CSV files and imported into Power BI.

---

## 📈 Power BI Dashboard

**Dashboard title:** *Customer Sentiment & Product Insight Dashboard*

### KPI Cards
- Total Reviews
- Average Rating
- Total Helpful Votes
- Recommendation Rate

### Visuals
| Visual | Purpose |
|---|---|
| Reviews by Age Group (column chart) | Shows which age groups review the most |
| Customer Sentiment Breakdown (donut chart) | Positive, neutral and negative share |
| Rating Distribution (bar chart) | Number of reviews per star rating |
| Top 5 Product Classes by Review Volume (treemap) | Most-reviewed product classes |
| Review Volume vs Recommendation Rate by Class (combo chart) | Compares volume with recommendation rate |

### Interactivity
- **Slicers** for *Age Group* and *Class Name*
- **Cross-filtering:** clicking any visual updates all the others, so you can see, for example, how negative reviews are spread across age groups and product classes.

---

## 💡 Key Insights

- **Most reviews are positive.** Around **77%** of reviews are positive and about **10%** are negative.
- **Ratings lean heavily towards 5 stars.** Roughly 10.9K reviews are 5-star, compared with about 4.3K for 4-star.
- **Reviews come mostly from customers aged 26 to 55**, and the **36-45** group is the largest. Customers under 18 write very few.
- **Dresses, Knits and Blouses** are the most-reviewed product classes.
- **Sentiment and recommendation are strongly linked.** Positive reviews average about **4.7 stars with a ~99% recommendation rate**, while negative reviews average about **1.7 stars with a recommendation rate of only ~4%**.

---

## 📁 Project Structure

```
├── data/
│   ├── raw_dataset.csv
│   ├── cleaned_dataset.csv
│   └── analysis_output.csv
├── notebooks/
│   └── data_cleaning_and_analysis.ipynb
├── powerbi/
│   └── customer_sentiment_dashboard.pbix
├── images/
│   └── dashboard_preview.png
└── README.md
```

---


## 🎓 What I Learned

- Cleaning a messy real-world dataset using Pandas
- Turning continuous values into meaningful groups with binning
- Using `groupby()` and `crosstab()` to find patterns
- Moving data from Python to Power BI
- Designing a clear dashboard with KPIs, slicers and cross-filtering
- Presenting data so that a non-technical person can understand it quickly

---

## 🚀 Future Improvements

- Run proper NLP sentiment analysis on the review text
- Add visualisations in Python using Matplotlib / Seaborn
- Build a simple predictive model for recommendation
- Add a time trend analysis if the dataset includes dates
- Publish the dashboard online and add the link here

---

## 📬 Contact

**Your Name**
- 🔗 LinkedIn: [your-linkedin-url](https://www.linkedin.com/in/rajputvansh/)

⭐ If you found this project useful, feel free to star the repository!
