Amazon Prime Movies & TV Shows — EDA and Power BI Dashboard
An end-to-end data analysis project exploring the Amazon Prime Movies and TV Shows catalogue through Exploratory Data Analysis (EDA) and an interactive Power BI dashboard.

The project uses catalogue, ratings, genre, country, cast, and crew information to understand the composition and characteristics of the content library and communicate findings through visual analysis.
Project Overview
Item	Details
Project	Amazon Prime Movies & TV Shows Trends
Project type	Exploratory Data Analysis + Data Visualization
Contribution	Individual project
Tools	Python, Pandas, NumPy, Matplotlib, Seaborn, Power BI
Data sources	Titles dataset and Credits dataset
Business Objective
Explore Amazon Prime's catalogue to understand its content mix, genres, ratings, release patterns, and regional distribution. Present the findings in a form that can support content-library analysis and business discussions.
Scope note: The datasets describe catalogue titles and associated metadata. They do not contain subscriber-level viewing activity, watch time, customer feedback, subscription status, or churn labels. Therefore, this project does not directly measure engagement, retention, or customer churn.

Problem Statement
A large streaming catalogue can be difficult to assess without structured analysis. This project examines the available titles and credits data to answer questions such as:
- How is the catalogue divided between Movies and TV Shows?
- Which genres and age-certification categories are most represented?
- How has the release-year distribution changed over time?
- What does the IMDb rating distribution look like?
- Which titles have unusually long runtimes?
- Which directors and contributors appear most frequently?
- How do runtimes vary across genres?
- Which production countries contribute the most titles?
- How do IMDb and TMDB metrics relate to one another?
Datasets
The project uses two related datasets connected through the common id field.
1. Titles Dataset
Contains title-level information.
Column	Description
id	Unique content identifier
title	Movie or TV show title
type	Movie or TV Show
description	Content description
release_year	Release year
age_certification	Age classification
runtime	Runtime in minutes
genres	Genre or genres associated with the title
production_countries	Production country or countries
seasons	Number of seasons
imdb_id	IMDb identifier
imdb_score	IMDb rating
imdb_votes	Number of IMDb votes
tmdb_popularity	TMDB popularity metric
tmdb_score	TMDB rating
Original dataset size: 9,871 rows × 15 columns, before duplicate removal.
2. Credits Dataset
Contains cast and crew information.
Column	Description
person_id	Person identifier
id	Related content identifier
name	Actor or director name
character	Character name
role	Role, such as ACTOR or DIRECTOR
Original dataset size: 124,235 rows × 5 columns.
Tools & Technologies
EDA
- Python — analysis and data processing
- Pandas — data cleaning and manipulation
- NumPy — numerical operations
- Matplotlib — charts and plots
- Seaborn — statistical visualizations
- Jupyter Notebook / Google Colab — development environment
Dashboard
- Power BI — interactive data visualization and reporting
Part 1 — Exploratory Data Analysis (EDA)
EDA Workflow
1. Load the titles and credits datasets.
2. Inspect dataset dimensions, columns, data types, summary statistics, and unique values.
3. Clean missing and duplicate records.
4. Prepare fields for analysis.
5. Perform univariate, bivariate, and multivariate analysis.
6. Create visualizations.
7. Interpret findings and derive business-oriented recommendations.
Data Cleaning & Preparation
The notebook documents the following preparation steps:
- Created working copies of the original titles and credits data.
- Removed rows with missing title values.
- Filled missing IMDb scores using the column mean.
- Filled missing runtime values using the column mean.
- Replaced missing age certifications and genres with "unknown".
- Removed the description column for the analysis.
- Reset the index and checked for remaining null values.
- Removed 3 duplicate records from the titles dataset and 56 duplicate records from the credits dataset.
Methodological note: Mean imputation changes the distribution of a variable and can reduce its apparent variability. The imputation approach should be considered when interpreting rating and runtime distributions.
EDA Questions & Visualizations
#	Analytical question	Visualization	Finding documented in the analysis
1	How is the catalogue split between Movies and TV Shows?	Count plot	Movies are more numerous than TV Shows.
2	Which age-certification categories are most represented?	Count plot	Adult/general-audience categories make up a large portion of the catalogue.
3	How does the number of titles vary by release year?	Line chart	The analysis reports an overall increase in titles across later release years.
4	Which genres are most common?	Horizontal bar chart	Drama, Comedy, Thriller, and Action are among the prominent genres.
5	What is the distribution of IMDb scores?	Histogram with KDE	Scores are concentrated mainly around 5–7.
6	Which movies have the longest runtimes?	Bar chart	A small number of titles have unusually long runtimes.
7	Which directors have the highest movie counts?	Bar chart	A relatively small group of directors contributes multiple titles.
8	How does runtime vary by genre?	Box plot	Runtime distributions and outliers vary across genres.
9	How do average TMDB scores vary by production country?	Horizontal bar chart	Average scores differ across production countries.
10	Which countries contribute the most titles?	Horizontal bar chart	The US, India, and the UK are among the major contributors.
11	How are numerical variables related?	Correlation heatmap	IMDb and TMDB scores show a moderate positive correlation (approximately 0.55, as reported in the analysis).
Key EDA Insights
- The catalogue contains more Movies than TV Shows.
- Drama, Comedy, Thriller, and Action are prominent genres.
- IMDb scores are concentrated largely in the middle range rather than at the extremes.
- Runtime varies across genres, with some notable outliers.
- Catalogue contributions are concentrated among a few major production countries.
- IMDb and TMDB ratings show a moderate positive association in the reported correlation analysis.
Business Recommendations
1. Maintain genre diversity: Continue assessing popular genres while leaving room for niche categories.
2. Review the movie–series mix: Evaluate whether the current balance aligns with the platform's content strategy.
3. Consider quality alongside volume: Catalogue size alone does not indicate content quality.
4. Improve metadata completeness: More complete age-certification and genre information can improve catalogue analysis and filtering.
5. Explore regional diversity: Assess opportunities to represent more production regions.
6. Use ratings carefully: IMDb and TMDB scores can provide useful context, but they are not direct measures of subscriber satisfaction.
Part 2 — Power BI Dashboard
The Power BI dashboard presents the catalogue analysis in an interactive visual format. It complements the Python EDA by allowing users to explore key catalogue dimensions and compare categories through dashboard visuals.
Dashboard Coverage
The dashboard work described for this project includes analysis of:
- Overall catalogue composition and summary cards
- Movies vs TV Shows
- Genre distribution
- Release-year trends
- Country-wise content distribution
- Ratings and top-rated titles
- Actor and director information
Dashboard Purpose
The dashboard is intended to make the catalogue easier to explore by bringing important dimensions into one visual reporting experience. It helps users move from individual EDA findings to a consolidated view of the content library.
Dashboard Preview
Add screenshots of the actual Power BI report here before publishing the repository. If the dashboard contains multiple report pages, add one screenshot per page and briefly describe each page.

Example Markdown image syntax:
![Amazon Prime Power BI Dashboard](images/amazon-prime-dashboard.png)
Only add screenshots that match the final published dashboard.
Overall Project Takeaways
This project combines two complementary approaches:
- EDA in Python: data inspection, cleaning, statistical exploration, visual analysis, and interpretation.
- Power BI dashboard: visual presentation and interactive exploration of catalogue dimensions.
Together, they demonstrate a workflow for turning raw catalogue data into structured analysis and clear visual reporting.
Limitations
- The analysis is based on catalogue metadata and ratings available in the supplied datasets.
- Missing values and the selected imputation approach may affect some results.
- IMDb and TMDB scores are external rating metrics, not direct measures of Amazon Prime customer satisfaction.
- Correlation does not imply causation.
- The data does not include subscriber-level behaviour, viewing duration, subscription history, or churn outcomes.
- Dashboard descriptions and conclusions should be checked against the final published Power BI report before sharing.
Future Improvements
- Add more detailed comparisons between Movies and TV Shows.
- Explore cast and director contributions in greater depth.
- Add filters and drill-through views in Power BI where appropriate.
- Include additional time-based and country-level comparisons.
- If subscriber-level data becomes available, investigate viewing behaviour and retention separately.
Repository Structure
Update the filenames below to match the files in the final GitHub repository.
Amazon-Prime-Movies-and-TV-Shows/
│
├── data/
│   ├── titles.csv
│   └── credits.csv
│
├── notebooks/
│   └── Amazon Prime TV Shows and Movies EDA.ipynb
│
├── dashboard/
│   └── Amazon_Prime_Dashboard.pbix
│
├── images/
│   └── amazon-prime-dashboard.png
│
└── README.md
How to Run the EDA Notebook
1. Clone the repository:
git clone https://github.com/Jyotiyadav010/Amazon-Prime-Tv-shows-and-Movies-Trends-EDA-.git
2. Install the required Python libraries:
pip install pandas numpy matplotlib seaborn
3. Open the notebook using Jupyter Notebook, JupyterLab, VS Code, or Google Colab.
4. Keep the dataset paths consistent with the notebook.
5. Run the notebook cells in sequence.
Dashboard Access
Open the .pbix file in Power BI Desktop. Replace the example filename above with the actual dashboard filename in the repository.
Author
Jyoti Yadav

GitHub: Jyotiyadav010

## Dashboard Preview

![Dashboard](https://github.com/Jyotiyadav010/amazon-prime-powerbi-dashboard/blob/main/amazon-prime-powerbi-dashboard.png)

