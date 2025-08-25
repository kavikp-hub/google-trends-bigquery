Google Trends Analytics with BigQuery

This project explores Google Search Trends using the Google Cloud Public Dataset:
bigquery-public-data.google_trends.top_terms.

I used SQL queries in BigQuery to analyze search interest in Artificial Intelligence and other trending terms over time.

🚀 Tech Stack

Google BigQuery (Public Datasets)

SQL

GitHub (for project documentation & showcase)

📊 Query 1: AI Trends Over Time
SELECT
  refresh_date AS date,
  SUM(score) AS trend_score
FROM
  `bigquery-public-data.google_trends.top_terms`
WHERE
  term = 'Artificial Intelligence'
GROUP BY
  date
ORDER BY
  date ASC;

📈 Query 2: Top 10 Trending Terms on a Specific Date
SELECT
  refresh_date,
  term,
  score
FROM
  `bigquery-public-data.google_trends.top_terms`
WHERE
  refresh_date = '2024-08-01'
ORDER BY
  score DESC
LIMIT 10;

💡 Learnings

Using public datasets in BigQuery

Writing SQL queries for trend analysis

Extracting meaningful insights from search data
