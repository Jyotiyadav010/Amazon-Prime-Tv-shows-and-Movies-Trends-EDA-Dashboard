# 🎬 Amazon Prime TV Shows & Movies Trends — EDA

An exploratory data analysis project on the **Amazon Prime Movies and TV Shows catalogue** to understand content distribution, audience targeting, content quality, genre preferences, regional availability, runtime patterns, creator contribution, and relationships between ratings and popularity metrics.

The analysis uses **Python, Pandas, NumPy, Matplotlib, and Seaborn** to clean, explore, visualize, and interpret the dataset from a business perspective.

---

## 📌 Project Overview

### Project Type

**Exploratory Data Analysis (EDA)**

### Contribution

**Individual Project**

### Business Objective

The primary business objective is to understand Amazon Prime's content strategy and audience preferences through data analysis, with the broader goal of supporting:

* Higher user engagement
* Better content recommendations
* Improved content acquisition decisions
* Better audience targeting
* Subscriber retention
* Reduced customer churn

---

## 🎯 Problem Statement

Amazon Prime faces the challenge of maintaining an engaging, diverse, and high-quality content library to attract and retain subscribers.

This project analyzes Amazon Prime's movies and TV shows data to identify:

* What type of content dominates the platform?
* Which age groups are primarily targeted?
* How has content availability changed over time?
* Which genres dominate the catalogue?
* What is the overall content quality based on IMDb ratings?
* Which titles have unusually long runtimes?
* Which directors contribute the most movies?
* How does runtime vary across genres?
* Which countries produce highly rated content?
* Which countries contribute the most content?
* How are ratings, votes, popularity, and other numerical variables related?

---

# 📊 Dataset

The project uses two datasets:

### 1. Titles Dataset

Contains information about movies and TV shows, including:

| Column                 | Description                      |
| ---------------------- | -------------------------------- |
| `id`                   | Unique content identifier        |
| `title`                | Movie/TV show title              |
| `type`                 | Movie or TV Show                 |
| `description`          | Content description              |
| `release_year`         | Year of release                  |
| `age_certification`    | Age classification               |
| `runtime`              | Runtime in minutes               |
| `genres`               | Genres associated with the title |
| `production_countries` | Production country/countries     |
| `seasons`              | Number of seasons for TV shows   |
| `imdb_id`              | IMDb identifier                  |
| `imdb_score`           | IMDb rating                      |
| `imdb_votes`           | Number of IMDb votes             |
| `tmdb_popularity`      | TMDB popularity score            |
| `tmdb_score`           | TMDB rating                      |

The original titles dataset contains **9,871 rows and 15 columns** before duplicate removal.

### 2. Credits Dataset

Contains cast and crew information:

| Column      | Description                    |
| ----------- | ------------------------------ |
| `person_id` | Person identifier              |
| `id`        | Content identifier             |
| `name`      | Actor/director name            |
| `character` | Character played               |
| `role`      | Role such as ACTOR or DIRECTOR |

The credits dataset initially contains **124,235 records and 5 columns**.

The common `id` column allows the datasets to be connected for deeper analysis involving content and creators.

---

# 🛠️ Tech Stack

* **Python**
* **Pandas** — Data manipulation and analysis
* **NumPy** — Numerical operations
* **Matplotlib** — Data visualization
* **Seaborn** — Statistical visualization
* **Jupyter Notebook / Google Colab**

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
     ├── Shape
     ├── Columns
     ├── Data Types
     ├── Statistics
     └── Unique Values
     │
     ▼
Data Cleaning & Wrangling
     │
     ├── Duplicate Removal
     ├── Missing Value Handling
     ├── Column Removal
     └── Index Reset
     │
     ▼
Exploratory Data Analysis
     │
     ├── Univariate Analysis
     ├── Bivariate Analysis
     └── Multivariate Analysis
     │
     ▼
Visualization
     │
     ▼
Business Insights
     │
     ▼
Recommendations
```

---

# 🧹 Data Cleaning & Wrangling

The analysis first creates copies of the original datasets so that the raw data remains unchanged.

### Cleaning steps performed:

* Created copies of `titles` and `credits`.
* Removed rows with missing `title` values.
* Filled missing `IMDb scores` using the column mean.
* Filled missing `runtime` values using the column mean.
* Replaced missing `age_certification` with `"unknown"`.
* Replaced missing `genres` with `"unknown"`.
* Removed the `description` column because it was not required for the EDA.
* Reset the index after cleaning.
* Performed a final null-value check.

These steps are explicitly implemented in the notebook's data-wrangling section.

### Duplicate Handling

The analysis identified:

* **56 duplicate records** in the credits dataset.
* **3 duplicate records** in the titles dataset.

The duplicates were removed before further analysis.

---

# 📈 Exploratory Data Analysis & Visualizations

The project contains **11 major visualizations**, each selected to answer a specific analytical/business question.

---

## 1️⃣ Movies vs TV Shows

### Business Question

**How is Amazon Prime's content library distributed between Movies and TV Shows?**

### Visualization

**Count Plot**

```text
Content Type
     │
     ├── MOVIE
     └── TV SHOW
```

### Why Count Plot?

`type` is a categorical variable, so a count plot is appropriate for comparing the frequency of Movies and TV Shows.

### Key Insight

* Movies are significantly more numerous than TV Shows.
* Amazon Prime's content library is therefore **movie-dominant**.
* TV Shows represent a smaller portion of the catalogue.

### Business Impact

This can help Amazon Prime understand its existing content mix and make decisions about whether to maintain its strong movie catalogue or increase investment in TV series depending on audience demand.

---

## 2️⃣ Content Distribution by Age Certification

### Business Question

**What age groups are primarily targeted by Amazon Prime's content?**

### Visualization

**Count Plot**

### Why Count Plot?

Age certification is categorical, making a count plot suitable for comparing the number of titles across certification categories.

### Key Insights

* A large portion of the catalogue falls under **adult and general-audience certifications**.
* Comparatively less content is available for very young audiences.
* Some records have an `"unknown"` certification because of missing/incomplete metadata.

### Business Impact

* Helps identify Amazon Prime's major audience segments.
* Adult-oriented content can support targeted marketing.
* Increasing family/kids content could help expand the audience.
* Better age metadata can improve content filtering and recommendations.

---

## 3️⃣ Number of Titles Released Per Year

### Business Question

**How has Amazon Prime's content catalogue changed over time?**

### Visualization

**Line Chart**

### Why Line Chart?

`release_year` is a time-based variable. A line chart makes it easier to identify trends, growth, and changes over time.

### Key Insights

* The number of titles shows an overall increasing trend over the years.
* Recent years show a sharp increase in content releases.
* Earlier years contain comparatively fewer titles.
* This indicates significant expansion of the content catalogue over time.

### Business Impact

Increasing content availability can provide users with more choices and support engagement and retention.

However, rapid growth in content quantity should be balanced with **content quality** to avoid unnecessary production/acquisition costs or quality dilution.

---

# 4️⃣ Top 10 Genres on Amazon Prime

### Business Question

**Which genres dominate Amazon Prime's content library?**

### Visualization

**Horizontal Bar Chart**

### Why Horizontal Bar Chart?

Genres are categorical and multiple genres can be associated with a title.

A horizontal bar chart makes it easier to compare the frequency of multiple genres and read longer category names.

### Key Insights

The analysis identifies **Drama, Comedy, Thriller, and Action** among the dominant genres.

These genres appear much more frequently than many niche categories.

### Business Impact

Amazon Prime can use genre popularity to:

* Improve recommendation strategies.
* Prioritize popular genres during content acquisition.
* Support targeted marketing.
* Identify opportunities for niche-content expansion.

### Risk

Over-dependence on a few popular genres can lead to:

* Content saturation.
* Less genre diversity.
* Underserved niche audiences.

Therefore, Amazon Prime should balance mainstream genres with niche content.

---

# 5️⃣ Distribution of IMDb Scores

### Business Question

**What is the overall quality/rating distribution of Amazon Prime's content?**

### Visualization

**Histogram + KDE**

### Why Histogram + KDE?

`imdb_score` is a continuous numerical variable.

* Histogram shows frequency.
* KDE shows the overall distribution pattern.

### Key Insights

* Most IMDb scores are concentrated around **5–7**.
* The distribution is centered around approximately **6**.
* Very few titles have extremely low scores below 3.
* Very few titles have extremely high scores above 8.5.

### Business Impact

The platform has a large amount of average-to-good rated content.

However, there is an opportunity to invest in more **high-rated, premium, standout content** to improve:

* Viewer satisfaction
* Brand perception
* Recommendations
* Competitive positioning

---

# 6️⃣ Top 10 Movies by Runtime

### Business Question

**Which movies have the longest runtimes?**

### Visualization

**Bar Chart**

### Why Bar Chart?

The objective is to compare runtime values for individual movie titles.

### Key Insights

* Some titles have exceptionally long runtimes.
* **"9 Hours" and "Millennium"** stand out with unusually high runtimes.
* Other long titles fall approximately within the **250–330 minute** range.

These extreme values may represent special formats such as documentaries, experimental films, or extended content.

### Business Impact

Identifying unusually long content can help Amazon Prime:

* Improve content classification.
* Clearly communicate runtime to viewers.
* Target niche audiences interested in long-form content.
* Improve recommendation systems.

### Risk

Very long content may discourage casual viewers and reduce completion rates.

---

# 7️⃣ Top 10 Directors by Number of Movies

### Business Question

**Which directors have contributed the highest number of movies?**

### Visualization

**Bar Chart**

### Why Bar Chart?

Director is categorical and the number of movies is a count-based metric, making a bar chart ideal for ranking and comparison.

### Key Insights

* A relatively small group of directors contributes a large number of movies.
* **Joseph Kane** and **Sam Newfield** appear prominently among the frequent directors.
* The distribution is skewed: many directors contribute fewer movies, while a small group contributes significantly more.

### Business Impact

Amazon Prime can use this information to:

* Identify high-output creators.
* Strengthen successful creator partnerships.
* Build director-based collections/recommendations.
* Support acquisition and licensing decisions.

### Risk

Excessive dependence on a small group of directors could reduce creative diversity.

A balance between established and emerging creators can support long-term content variety.

---

# 8️⃣ Runtime Distribution by Genre

### Business Question

**How does content runtime vary across different genres?**

### Visualization

**Box Plot**

### Why Box Plot?

A box plot allows comparison of:

* Median
* Distribution
* Spread
* Variability
* Outliers

across different genres.

### Key Insights

* Comedy, Action, Romance, and Thriller generally have median runtimes around **80–110 minutes**.
* Documentary, History, and War show wider distributions and higher outliers.
* Reality and Animation tend to have shorter runtimes.
* Some extreme runtime outliers appear across genres.

### Business Impact

Runtime analysis can support:

* Better content classification.
* Short-form vs long-form recommendations.
* Time-based viewer targeting.
* More effective content scheduling.

For example:

**Casual viewers → shorter content**

**Long-form audiences → longer content**

---

# 9️⃣ Top 10 Production Countries by Average TMDB Score

### Business Question

**Which production countries produce the highest-rated content on average?**

### Visualization

**Horizontal Bar Chart**

### Why Horizontal Bar Chart?

The chart compares a numerical metric—average TMDB score—across multiple categorical countries.

### Key Insights

* Some production countries have noticeably higher average TMDB scores.
* This indicates variation in content reception across production regions.
* Certain countries appear to produce content with stronger average audience reception.

### Business Impact

Amazon Prime can use this information to:

* Identify high-performing production regions.
* Support international content acquisition.
* Develop region-specific content strategies.
* Inform global expansion decisions.
* Improve recommendations based on regional performance.

---

# 🔟 Top 10 Countries by Content Availability

### Business Question

**Which countries contribute the most content to Amazon Prime's catalogue?**

### Visualization

**Horizontal Bar Chart**

### Why Horizontal Bar Chart?

It clearly compares content counts across multiple countries and makes country names easy to read.

### Key Insights

A small number of countries dominate content availability.

The analysis highlights countries such as:

* **US**
* **IN**
* **GB**

among the major contributors.

This indicates that Amazon Prime's content library is geographically concentrated around major production hubs.

### Business Impact

This analysis can help Amazon Prime:

* Understand regional content dependency.
* Identify underrepresented markets.
* Plan geographical diversification.
* Develop regional acquisition strategies.

---

# 1️⃣1️⃣ Correlation Heatmap

### Business Question

**How are the numerical variables in the dataset related to each other?**

### Visualization

**Correlation Heatmap**

### Why Heatmap?

A correlation heatmap makes it easy to understand the:

* Strength
* Direction
* Relationship

between multiple numerical variables simultaneously.

### Key Insights

#### IMDb Score ↔ TMDB Score

A moderate positive correlation of approximately **0.55** indicates that the two rating platforms show a reasonable degree of consistency.

#### IMDb Votes ↔ TMDB Popularity

A positive relationship suggests that more popular content tends to receive more IMDb votes.

#### Release Year ↔ Seasons

A negative relationship was observed, suggesting that newer content tends to have fewer seasons.

#### Other Variables

Several other numerical relationships are weak or close to zero, indicating limited linear association.

### Business Impact

Correlation analysis can support:

* Feature selection.
* Recommendation-system design.
* Understanding rating consistency.
* Identifying relationships between popularity and audience engagement.

---

# 📋 Analysis Summary

| #  | Business Question                          | Visualization        | Main Finding                                                 |
| -- | ------------------------------------------ | -------------------- | ------------------------------------------------------------ |
| 1  | Movies vs TV Shows?                        | Count Plot           | Movies dominate the catalogue                                |
| 2  | Which age groups are targeted?             | Count Plot           | Adult/general audience content dominates                     |
| 3  | How has content changed over time?         | Line Chart           | Content releases increased over time                         |
| 4  | Which genres dominate?                     | Horizontal Bar Chart | Drama, Comedy, Thriller & Action are prominent               |
| 5  | What is the rating distribution?           | Histogram + KDE      | Most IMDb scores fall around 5–7                             |
| 6  | Which movies have extreme runtimes?        | Bar Chart            | Some titles have exceptionally long runtimes                 |
| 7  | Which directors contribute most?           | Bar Chart            | A small group contributes many movies                        |
| 8  | How does runtime vary by genre?            | Box Plot             | Runtime varies considerably across genres                    |
| 9  | Which countries have high average ratings? | Horizontal Bar Chart | Some regions have stronger average TMDB scores               |
| 10 | Which countries contribute most content?   | Horizontal Bar Chart | A few major countries dominate availability                  |
| 11 | How are numerical variables related?       | Correlation Heatmap  | Ratings and popularity metrics show meaningful relationships |

---

# 💼 Business Recommendations

Based on the complete EDA, the following recommendations can support Amazon Prime's content strategy:

### 1. Strengthen High-Performing Genres

Continue investing in popular genres such as Drama, Comedy, Thriller, and Action while maintaining genre diversity.

### 2. Expand Quality TV Shows

Movies dominate the catalogue, but high-quality TV series can encourage repeat visits and long-term engagement.

### 3. Focus on Quality, Not Only Quantity

The majority of IMDb ratings are concentrated in the average-to-good range. Investing in more premium, highly rated titles can strengthen the platform's competitive position.

### 4. Increase Family & Kids Content

Adult-oriented content dominates the age-certification distribution. More family-friendly content could help expand the audience.

### 5. Improve Runtime Classification

Extremely long content should have clear runtime information and appropriate classification to improve viewer expectations and experience.

### 6. Use Ratings & Popularity in Recommendations

IMDb and TMDB metrics can be incorporated into content discovery and recommendation strategies.

### 7. Diversify Production Regions

Since content availability is concentrated in a few major countries, Amazon Prime can explore underrepresented regions for global content expansion.

### 8. Diversify Creator Partnerships

While established high-output directors are valuable, investing in emerging and diverse creators can reduce creative dependency and increase content variety.

---

# 🔑 Key Takeaways

The analysis reveals that Amazon Prime's catalogue is:

* 🎬 **Movie-dominated**
* 👥 Largely focused on **adult/general audiences**
* 🎭 Strongly represented by **Drama, Comedy, Thriller and Action**
* 📈 Expanding its content catalogue over time
* ⭐ Concentrated around **average-to-good IMDb ratings**
* 🌍 Geographically concentrated around major production countries
* 🎥 Influenced by a relatively small group of high-output directors
* ⏱️ Characterized by significant runtime variation across genres
* 📊 Showing meaningful relationships between rating and popularity metrics

---

# 🏆 Overall Business Value

This project demonstrates how exploratory data analysis can convert raw entertainment data into actionable business insights.

The findings can help support decisions around:

```text
Content Acquisition
       ↓
Genre Strategy
       ↓
Audience Targeting
       ↓
Recommendation Systems
       ↓
Content Quality
       ↓
Regional Expansion
       ↓
Viewer Satisfaction
       ↓
Subscriber Retention
```

---

# ⚠️ Limitations

* The analysis is based on the available catalogue metadata.
* Missing values exist in several original columns.
* IMDb and TMDB scores represent rating-platform measurements and should not be treated as direct measures of customer satisfaction.
* Correlation does not imply causation.
* The analysis identifies patterns and associations rather than proving direct causes of customer churn.

---

# 🚀 Future Improvements

* Build an interactive dashboard using **Power BI / Tableau / Streamlit**.
* Perform deeper analysis of Movies vs TV Shows separately.
* Analyze cast-level contribution and popularity.
* Build a content recommendation system.
* Perform sentiment analysis on descriptions/reviews where available.
* Use advanced statistical analysis to study factors associated with higher ratings.
* Develop predictive models for content popularity or engagement.

---

# 📁 Project Structure

```text
Amazon-Prime-Tv-shows-and-Movies-Trends-EDA/
│
├── Amazon Prime TV Shows and Movies EDA.ipynb
├── titles.csv
├── credits.csv
├── README.md
└── ...
```

---

# ▶️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/Jyotiyadav010/Amazon-Prime-Tv-shows-and-Movies-Trends-EDA-.git
```

### 2. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn
```

### 3. Open the notebook

Open the `.ipynb` file using:

* Google Colab
* Jupyter Notebook
* JupyterLab
* VS Code

### 4. Run the notebook

Run the cells sequentially to reproduce the analysis and visualizations.

---

# 👩‍💻 Author

**Jyoti Yadav**

GitHub: **Jyotiyadav010**

---

⭐ If you found this project useful, consider giving it a star!

## 📂 Dataset
Public Amazon Prime Movies and TV Shows dataset.

## 📘 Notebook
The complete analysis is available in the Jupyter Notebook (`.ipynb`) file in this repository.

## Dashboard Preview

![Dashboard](https://github.com/Jyotiyadav010/amazon-prime-powerbi-dashboard/blob/main/amazon-prime-powerbi-dashboard.png)

