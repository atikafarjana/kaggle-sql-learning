# Kaggle SQL Learning & Data Analysis

## Project Overview
This repository documents my hands-on learning journey through Kaggle's Intro to SQL course. I used Google BigQuery to explore real-world datasets and practice SQL queries.

## Course Information
- **Platform:** Kaggle
- **Course:** Intro to SQL
- **Database:** Google BigQuery
- **Language:** SQL

## Skills & Concepts Learned

1. SELECT and FROM – Retrieving data from tables.
2. WHERE – Filtering records based on conditions.
3. GROUP BY – Grouping records for analysis.
4. HAVING – Filtering aggregated results.
5. COUNT(), AVG(), SUM() – Performing calculations.
6. ORDER BY – Sorting query results.
7. JOIN – Combining data from multiple tables.
8. Common Table Expressions (CTEs) – Organizing complex queries.

## Practical Exercises

### 1. Air Quality Analysis
- Identified countries reporting pollution in ppm.
- Retrieved records where pollution values were exactly zero.
- Explored timestamp and geographic fields.

### 2. Hacker News Analysis
- Identified prolific commenters.
- Explored deleted comments.
- Practiced GROUP BY and COUNT().

### 3. World Bank Education Data
- Analyzed government expenditure on education.
- Explored indicator codes with sufficient records.
- Practiced AVG(), GROUP BY and ORDER BY.

### 4. Chicago Taxi Trips Analysis
- Identified the taxi trips dataset.
- Inspected data quality issues.
- Counted trips by year and month.
- Explored average trip speed using SQL.

### 5. Stack Overflow Data Analysis
- Filtered questions containing the BigQuery tag.
- Used INNER JOIN to connect questions and answers.
- Identified users answering BigQuery-related questions.

## Example SQL Queries

### Filtering Data
```sql
SELECT country
FROM `bigquery-public-data.openaq.global_air_quality`
WHERE unit = 'ppm';
```

### Aggregation
```sql
SELECT parent, COUNT(*) AS NumPosts
FROM `bigquery-public-data.hacker_news.full`
GROUP BY parent
HAVING COUNT(*) > 10;
```

### Joining Tables
```sql
SELECT
    a.id,
    a.body,
    a.owner_user_id
FROM `bigquery-public-data.stackoverflow.posts_questions` AS q
INNER JOIN `bigquery-public-data.stackoverflow.posts_answers` AS a
ON q.id = a.parent_id
WHERE q.tags LIKE '%bigquery%';
```

## Key Takeaways
Through these exercises, I learned how to retrieve, filter, group, aggregate, and combine data using SQL. I also gained practical experience working with public datasets through Google BigQuery.

## Certificate
## 🏆 Certificate of Completion

Successfully completed the **Intro to SQL** course on Kaggle.

**https://github.com/atikafarjana/kaggle-sql-learning/blob/main/Intro%20to%20SQL%20Certificate.png**

**Platform:** Kaggle  
**Course:** Intro to SQL  
**Completion Date:** November 29, 2026

## Conclusion
This project represents my first practical step toward developing data analysis skills. I plan to continue practicing SQL and exploring larger datasets.

---
**Learning by doing | Kaggle SQL | 2026**
