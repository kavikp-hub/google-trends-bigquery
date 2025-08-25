# Google Trends BigQuery Analysis  

This project explores Google Trends data using BigQuery.  
It includes sample SQL queries to analyze AI-related search trends worldwide.  

---

## Features  
- Analyze top Google search trends with BigQuery  
- SQL queries for trend analysis  
- Beginner-friendly project for portfolio & learning  

---

## Queries  

**Query 1: AI Trends Over Time**  
SELECT  
  refresh_date AS date,  
  SUM(score) AS trend_score  
FROM  
  bigquery-public-data.google_trends.top_terms  
WHERE  
  term = 'Artificial Intelligence'  
GROUP BY  
  date  
ORDER BY  
  date ASC;  

**Query 2: Top 10 Trending AI-related Terms**  
SELECT  
  term,  
  SUM(score) AS total_score  
FROM  
  bigquery-public-data.google_trends.top_terms  
WHERE  
  term LIKE '%AI%' OR term LIKE '%Artificial Intelligence%'  
GROUP BY  
  term  
ORDER BY  
  total_score DESC  
LIMIT 10;  

**Query 3: Compare "AI" vs "Machine Learning"**  
SELECT  
  refresh_date AS date,  
  term,  
  SUM(score) AS trend_score  
FROM  
  bigquery-public-data.google_trends.top_terms  
WHERE  
  term IN ('Artificial Intelligence', 'Machine Learning')  
GROUP BY  
  date, term  
ORDER BY  
  date ASC;  

---

## How to Run  
1. Open Google BigQuery Console  
2. Copy any of the queries from above  
3. Run them on the dataset: bigquery-public-data.google_trends.top_terms  
4. View results in table or chart format  

---

## Learning Outcome  
- Hands-on experience with SQL in BigQuery  
- Understanding Google Trends data  
- Beginner-friendly project for resume & GitHub portfolio  

---
