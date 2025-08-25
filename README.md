Google Trends Analytics with BigQuery
📌 Project Overview

This project explores Google Search Trends using the Google Cloud Public Dataset bigquery-public-data.google_trends.top_terms.
I used SQL queries in BigQuery to analyze search interest in "Artificial Intelligence" and other trending terms over time.

🛠️ Tech Stack

Google BigQuery (public datasets)

SQL

GitHub (for project documentation & showcase)

📊 Queries & Insights
1️⃣ AI Trends Over Time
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


📈 Insight:
This query shows how global interest in Artificial Intelligence has grown steadily over the last decade, reflecting its rise in technology and media.

2️⃣ Top 10 Trending Terms on a Specific Date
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


📈 Insight:
This query returns the Top 10 trending terms on 1st August 2024. It highlights what people were searching for the most on that day.

🚀 How to Use

Open Google BigQuery in Google Cloud Console.

Copy and run the SQL queries above.

Modify the term or refresh_date to explore different topics.

📝 Project Learnings

Learned how to use public datasets in BigQuery.

Practiced writing SQL queries for trend analysis.

Discovered how to extract meaningful insights from search data.
