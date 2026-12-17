# 🎬 Amazon Prime TV Shows & Movies Trends — EDA & Power BI Dashboard

An exploratory data analysis and business intelligence project on the **Amazon Prime Movies and TV Shows catalogue** to understand content distribution, audience targeting, content quality, genre preferences, regional availability, runtime patterns, and relationships between ratings and popularity metrics.

This project uses **Python, Pandas, NumPy, Matplotlib, Seaborn, and Power BI** to transform raw catalogue data into meaningful insights and interactive visualizations.

---

## 📌 Project Overview

### Project Type

**Exploratory Data Analysis (EDA) & Business Intelligence Dashboard**

### Contribution

**Individual Project**

### Business Objective

The primary objective of this project is to analyze Amazon Prime's content catalogue and understand its content strategy through data-driven insights.

The analysis aims to support:

- Better content acquisition decisions
- Improved audience targeting
- Genre-based content strategy
- Better content recommendations
- Understanding content quality and ratings
- Regional content expansion

---

## 🎯 Problem Statement

Amazon Prime needs to maintain a diverse, engaging, and high-quality content library to attract and retain subscribers.

This project analyzes the Movies and TV Shows catalogue to answer the following business questions:

- What type of content dominates the platform?
- Which age groups are primarily targeted?
- How has content availability changed over time?
- Which genres dominate the catalogue?
- What is the overall content quality based on IMDb ratings?
- Which titles have unusually long runtimes?
- Which directors contribute the most movies?
- How does runtime vary across genres?
- Which countries produce highly rated content?
- Which countries contribute the most content?
- How are ratings, votes, and popularity metrics related?

---

# 📊 Dataset

The project uses two datasets:

### 1. Titles Dataset

Contains information about movies and TV shows, including:

- Content ID
- Title
- Type (Movie or TV Show)
- Release Year
- Age Certification
- Runtime
- Genres
- Production Countries
- Seasons
- IMDb Score
- IMDb Votes
- TMDB Popularity
- TMDB Score

The original titles dataset contains **9,871 rows and 15 columns** before duplicate removal.

### 2. Credits Dataset

Contains information about cast and crew members, including:

- Person ID
- Content ID
- Name
- Character
- Role (Actor or Director)

The credits dataset initially contains **124,235 records and 5 columns**.

The common `id` column connects both datasets for further analysis of content and creators.

---

# 🛠️ Tech Stack

- **Python** — Programming language
- **Pandas** — Data manipulation and analysis
- **NumPy** — Numerical operations
- **Matplotlib** — Data visualization
- **Seaborn** — Statistical visualization
- **Power BI** — Interactive dashboard and business reporting
- **Jupyter Notebook / Google Colab** — EDA environment

---

# 🔄 EDA Workflow

```text
Raw Dataset
     │
     ▼
Data Loading
     │
     ▼
Data Understanding
     │
     ▼
Data Cleaning & Wrangling
     │
     ▼
Exploratory Data Analysis
     │
     ▼
Data Visualization
     │
     ▼
Business Insights
     │
     ▼
Business Recommendations
```

---

# 🧹 Data Cleaning & Wrangling

The analysis first creates copies of the original datasets to preserve the raw data.

### Cleaning Steps

- Created copies of the original `titles` and `credits` datasets.
- Checked dataset shape, column names, data types, and missing values.
- Removed rows with missing title values.
- Filled missing IMDb scores using the column mean.
- Filled missing runtime values using the column mean.
- Replaced missing age certifications with `"unknown"`.
- Replaced missing genres with `"unknown"`.
- Dropped the description column because it was not required for the analysis.
- Reset the index after cleaning.
- Performed a final null-value check.

### Duplicate Handling

- Identified and removed 3 duplicate records from the titles dataset.
- Identified and removed 56 duplicate records from the credits dataset.

---

# 📈 Exploratory Data Analysis (EDA)

The EDA was performed using Python to identify patterns, trends, distributions, and relationships within the Amazon Prime catalogue.

## 1️⃣ Movies vs TV Shows

**Business Question:** How is Amazon Prime's content library distributed between Movies and TV Shows?

**Visualization:** Count Plot

### Key Insights

- Movies are significantly more numerous than TV Shows.
- Amazon Prime's catalogue is movie-dominant.
- TV Shows represent a smaller portion of the catalogue.

## 2️⃣ Content Distribution by Age Certification

**Business Question:** What age groups are primarily targeted by Amazon Prime's content?

**Visualization:** Count Plot

### Key Insights

- A large portion of the catalogue falls under adult and general-audience certifications.
- Comparatively less content is available for very young audiences.
- Some records have unknown age certification because of missing metadata.

## 3️⃣ Number of Titles Released Per Year

**Business Question:** How has Amazon Prime's content catalogue changed over time?

**Visualization:** Line Chart

### Key Insights

- The number of titles shows an overall increasing trend over the years.
- Recent years show a sharp increase in content releases.
- Earlier years contain comparatively fewer titles.

## 4️⃣ Top 10 Genres on Amazon Prime

**Business Question:** Which genres dominate Amazon Prime's content library?

**Visualization:** Horizontal Bar Chart

### Key Insights

- Drama, Comedy, Thriller, and Action are among the dominant genres.
- These genres appear more frequently than many niche categories.
- Genre popularity can help guide content acquisition and recommendation strategies.

## 5️⃣ Distribution of IMDb Scores

**Business Question:** What is the overall rating distribution of Amazon Prime's content?

**Visualization:** Histogram with KDE

### Key Insights

- Most IMDb scores are concentrated around 5–7.
- The distribution is centered around approximately 6.
- Very few titles have extremely low or extremely high ratings.

## 6️⃣ Top 10 Movies by Runtime

**Business Question:** Which movies have the longest runtimes?

**Visualization:** Bar Chart

### Key Insights

- Some titles have exceptionally long runtimes.
- "9 Hours" and "Millennium" stand out with unusually high runtimes.
- Runtime analysis can help improve content classification and viewer expectations.

## 7️⃣ Top 10 Directors by Number of Movies

**Business Question:** Which directors have contributed the highest number of movies?

**Visualization:** Bar Chart

### Key Insights

- A relatively small group of directors contributes a large number of movies.
- Joseph Kane and Sam Newfield appear prominently among frequent directors.
- Many directors contribute fewer movies, while a smaller group contributes significantly more.

## 8️⃣ Runtime Distribution by Genre

**Business Question:** How does content runtime vary across different genres?

**Visualization:** Box Plot

### Key Insights

- Comedy, Action, Romance, and Thriller generally have median runtimes around 80–110 minutes.
- Documentary, History, and War show wider distributions and higher outliers.
- Reality and Animation tend to have shorter runtimes.
- Some extreme runtime outliers appear across genres.

## 9️⃣ Top 10 Production Countries by Average TMDB Score

**Business Question:** Which production countries have the highest average TMDB scores?

**Visualization:** Horizontal Bar Chart

### Key Insights

- Average TMDB scores vary across production countries.
- Some production countries show higher average scores than others.
- This analysis helps identify regional differences in content ratings.

## 🔟 Top 10 Countries by Content Availability

**Business Question:** Which countries contribute the most content to Amazon Prime's catalogue?

**Visualization:** Horizontal Bar Chart

### Key Insights

- A small number of countries dominate content availability.
- US, IN, and GB are among the major contributors.
- The catalogue is geographically concentrated around major production countries.

## 1️⃣1️⃣ Correlation Heatmap

**Business Question:** How are numerical variables in the dataset related to each other?

**Visualization:** Correlation Heatmap

### Key Insights

- IMDb Score and TMDB Score show a moderate positive correlation of approximately 0.55.
- IMDb Votes and TMDB Popularity show a positive relationship.
- Release Year and Seasons show a negative relationship.

### Business Value

Correlation analysis helps understand relationships between numerical variables and supports further analytical investigation.

---

# 📊 EDA Analysis Summary

| # | Business Question | Visualization | Main Finding |
|---|---|---|---|
| 1 | Movies vs TV Shows? | Count Plot | Movies dominate the catalogue |
| 2 | Which age groups are targeted? | Count Plot | Adult/general audience content dominates |
| 3 | How has content changed over time? | Line Chart | Content releases increased over time |
| 4 | Which genres dominate? | Bar Chart | Drama, Comedy, Thriller and Action are prominent |
| 5 | What is the rating distribution? | Histogram | Most IMDb scores fall around 5–7 |
| 6 | Which movies have extreme runtimes? | Bar Chart | Some titles have exceptionally long runtimes |
| 7 | Which directors contribute most? | Bar Chart | A small group contributes many movies |
| 8 | How does runtime vary by genre? | Box Plot | Runtime varies across genres |
| 9 | Which countries have high average ratings? | Bar Chart | Average TMDB scores vary by country |
| 10 | Which countries contribute most content? | Bar Chart | A few major countries dominate availability |
| 11 | How are numerical variables related? | Heatmap | Ratings and popularity metrics show relationships |

---

# 📊 Power BI Dashboard

After completing the exploratory data analysis, an interactive dashboard was developed using **Microsoft Power BI** to present important findings in a clear and business-friendly format.

### Dashboard Objectives

- Provide an overview of Amazon Prime's content catalogue.
- Compare Movies and TV Shows.
- Understand genre distribution.
- Analyze content release trends.
- Explore country-wise content availability.
- Examine ratings and top-rated titles.
- Explore actors and directors associated with the catalogue.

### Key Dashboard Components

## 1️⃣ Summary Cards

Displays important catalogue-level metrics to provide a quick overview of the platform's content library.

## 2️⃣ Movies vs TV Shows

Visual comparison of the distribution of Movies and TV Shows to understand the content mix.

## 3️⃣ Genre Analysis

Highlights the most frequently represented genres and helps identify dominant content categories.

## 4️⃣ Release Year Trend

Shows how the content catalogue has changed over time and highlights release patterns.

## 5️⃣ Country-wise Content Distribution

Provides insights into the countries contributing content to the Amazon Prime catalogue.

## 6️⃣ Ratings & Top-rated Titles

Helps explore content ratings and identify highly rated titles.

## 7️⃣ Actors & Directors Analysis

Provides information about cast and creator contributions to the content catalogue.

### Dashboard Preview

<!-- Add your actual Power BI dashboard screenshot here -->

![Amazon Prime Power BI Dashboard](dashboard-screenshot.png)

---

# 💡 Key Business Insights

Based on the combined EDA and dashboard analysis:

- Movies represent a larger share of the content catalogue than TV Shows.
- Drama, Comedy, Thriller, and Action are among the major genres.
- Content availability has increased over the years.
- Most IMDb ratings are concentrated around the 5–7 range.
- A few major production countries contribute a significant portion of the catalogue.
- Ratings and popularity metrics show positive relationships.
- Runtime varies across different genres.

---

# 💼 Business Recommendations

### 1. Strengthen High-Performing Genres

Continue investing in popular genres such as Drama, Comedy, Thriller, and Action while maintaining genre diversity.

### 2. Expand Quality TV Shows

Movies dominate the catalogue, but high-quality TV series can encourage repeat visits and long-term engagement.

### 3. Focus on Quality, Not Only Quantity

Investing in more premium, highly rated titles can strengthen the platform's competitive position.

### 4. Increase Family & Kids Content

More family-friendly content could help expand the audience.

### 5. Improve Runtime Classification

Extremely long content should have clear runtime information and appropriate classification.

### 6. Use Ratings & Popularity in Recommendations

IMDb and TMDB metrics can be explored to support content discovery and recommendation strategies.

### 7. Diversify Production Regions

Amazon Prime can explore underrepresented regions for global content expansion.

### 8. Diversify Creator Partnerships

Investing in emerging and diverse creators can increase content variety and reduce creative dependency.

---

# 🔑 Key Takeaways

- 🎬 Movies dominate the content catalogue.
- 👥 Adult/general audience content represents a significant share.
- 🎭 Drama, Comedy, Thriller, and Action are prominent genres.
- 📈 Content releases have increased over time.
- ⭐ Most IMDb ratings fall within the 5–7 range.
- 🌍 A few major production countries contribute a large share of the catalogue.
- 🎥 A relatively small group of directors contributes many movies.
- ⏱️ Runtime patterns vary across genres.
- 📊 Ratings and popularity metrics show relationships.

---

# 🏆 Overall Business Value

This project demonstrates how data analysis and business intelligence tools can convert raw entertainment catalogue data into meaningful insights.

The EDA helps identify patterns and trends, while the Power BI dashboard presents important findings in an interactive and business-friendly format.

The findings can support decision-making in areas such as:

```text
Content Acquisition
       ↓
Genre Strategy
       ↓
Audience Targeting
       ↓
Content Quality Analysis
       ↓
Regional Expansion
       ↓
Recommendation Strategy
       ↓
Better Viewer Experience
```

---

# ⚠️ Limitations

- The analysis is based on available catalogue metadata.
- Missing values exist in several original columns.
- IMDb and TMDB scores represent rating-platform measurements and should not be treated as direct measures of customer satisfaction.
- Correlation does not imply causation.
- The analysis identifies patterns and associations rather than proving direct causes of customer churn.
- The datasets do not contain subscriber-level viewing behaviour, retention, or churn information.

---

# 🚀 Future Improvements

- Perform deeper analysis of Movies and TV Shows separately.
- Analyze cast-level contribution and popularity.
- Build a content recommendation system.
- Perform sentiment analysis on descriptions or reviews where available.
- Use advanced statistical analysis to study factors associated with higher ratings.
- Develop predictive models for content popularity or engagement.
- Enhance the Power BI dashboard with additional interactive filters and KPIs.

---

# 📁 Project Structure

```text
Amazon-Prime-Tv-shows-and-Movies/
│
├── Amazon Prime TV Shows and Movies EDA.ipynb
├── titles.csv
├── credits.csv
│
├── Dashboard/
│   ├── Amazon_Prime_Dashboard.pbix
│   └── dashboard-screenshot.png
│
└── README.md
```

---

# ▶️ How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/Jyotiyadav010/Amazon-Prime-Tv-shows-and-Movies-Trends-EDA-.git
```

### 2. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn
```

### 3. Open the Notebook

Open the `.ipynb` file using:

- Google Colab
- Jupyter Notebook
- JupyterLab
- VS Code

### 4. Run the Notebook

Run the cells sequentially to reproduce the analysis and visualizations.

### 5. Open the Power BI Dashboard

Open the `.pbix` file using Power BI Desktop to explore the interactive dashboard.

---

# 👩‍💻 Author

**Jyoti Yadav**

GitHub: [Jyotiyadav010](https://github.com/Jyotiyadav010)

---

⭐ If you found this project useful, consider giving it a star!

## Dashboard Preview

![Dashboard](https://github.com/Jyotiyadav010/amazon-prime-powerbi-dashboard/blob/main/amazon-prime-powerbi-dashboard.png)

