# 🗄️ SQLite Database Usage Guide

## Quick Start

### Connection Setup
```python
import sqlite3
import pandas as pd

db_path = '/media/ayushz/New Volume/exam/work/datasets/playstore_data.db'
conn = sqlite3.connect(db_path)
```

### Load Full Tables
```python
df_apps = pd.read_sql_query("SELECT * FROM Play_Store_Data_2", conn)
df_reviews = pd.read_sql_query("SELECT * FROM User_Reviews_Data_2", conn)
```

---

## Common Queries

### 1. Top Rated Apps by Category
```sql
SELECT 
    Category,
    App,
    Rating,
    Reviews,
    Type
FROM Play_Store_Data_2
WHERE Reviews >= 50
ORDER BY Category, Rating DESC
LIMIT 20
```

### 2. Sentiment Distribution by App
```sql
SELECT 
    App,
    COUNT(*) as Total_Reviews,
    SUM(CASE WHEN Sentiment = 'Positive' THEN 1 ELSE 0 END) as Positive_Count,
    SUM(CASE WHEN Sentiment = 'Negative' THEN 1 ELSE 0 END) as Negative_Count,
    SUM(CASE WHEN Sentiment = 'Neutral' THEN 1 ELSE 0 END) as Neutral_Count,
    ROUND(AVG(Sentiment_Polarity), 4) as Avg_Polarity,
    ROUND(AVG(Sentiment_Subjectivity), 4) as Avg_Subjectivity
FROM User_Reviews_Data_2
GROUP BY App
ORDER BY Total_Reviews DESC
```

### 3. Free vs Paid Apps Performance
```sql
SELECT 
    Type,
    COUNT(*) as App_Count,
    ROUND(AVG(Rating), 2) as Avg_Rating,
    ROUND(AVG(Reviews), 0) as Avg_Reviews,
    ROUND(AVG(Price), 2) as Avg_Price
FROM Play_Store_Data_2
GROUP BY Type
```

### 4. Category Statistics
```sql
SELECT 
    Category,
    COUNT(*) as App_Count,
    ROUND(AVG(Rating), 2) as Avg_Rating,
    MIN(Rating) as Min_Rating,
    MAX(Rating) as Max_Rating,
    ROUND(AVG(Reviews), 0) as Avg_Reviews
FROM Play_Store_Data_2
GROUP BY Category
ORDER BY App_Count DESC
```

### 5. Apps with Mixed Sentiment
```sql
SELECT 
    App,
    COUNT(*) as Total_Reviews,
    ROUND(100.0 * SUM(CASE WHEN Sentiment = 'Positive' THEN 1 ELSE 0 END) / COUNT(*), 1) as Positive_Pct,
    ROUND(100.0 * SUM(CASE WHEN Sentiment = 'Negative' THEN 1 ELSE 0 END) / COUNT(*), 1) as Negative_Pct
FROM User_Reviews_Data_2
GROUP BY App
HAVING COUNT(*) >= 30
ORDER BY ABS(
    SUM(CASE WHEN Sentiment = 'Positive' THEN 1 ELSE 0 END) - 
    SUM(CASE WHEN Sentiment = 'Negative' THEN 1 ELSE 0 END)
) ASC
LIMIT 10
```

### 6. Polarity Score Analysis
```sql
SELECT 
    App,
    COUNT(*) as Review_Count,
    ROUND(AVG(Sentiment_Polarity), 4) as Avg_Polarity,
    ROUND(MIN(Sentiment_Polarity), 4) as Min_Polarity,
    ROUND(MAX(Sentiment_Polarity), 4) as Max_Polarity,
    ROUND(SQRT(AVG(Sentiment_Polarity * Sentiment_Polarity)), 4) as Polarity_StdDev
FROM User_Reviews_Data_2
GROUP BY App
ORDER BY Avg_Polarity DESC
```

---

## Python Analysis Recipes

### Recipe 1: Get App with Sentiment Summary
```python
def get_app_summary(app_name):
    query = """
    SELECT 
        p.App,
        p.Category,
        p.Rating,
        p.Reviews,
        COUNT(r.App) as Review_Count,
        ROUND(AVG(r.Sentiment_Polarity), 4) as Avg_Polarity
    FROM Play_Store_Data_2 p
    LEFT JOIN User_Reviews_Data_2 r ON p.App = r.App
    WHERE p.App = ?
    GROUP BY p.App
    """
    return pd.read_sql_query(query, conn, params=(app_name,))

# Usage
summary = get_app_summary('Crossy Road')
print(summary)
```

### Recipe 2: Compare Ratings vs Sentiment
```python
def compare_ratings_sentiment():
    query = """
    SELECT 
        p.App,
        p.Rating,
        p.Category,
        COUNT(r.App) as Review_Count,
        ROUND(AVG(r.Sentiment_Polarity), 4) as Avg_Polarity,
        CASE 
            WHEN p.Rating >= 4.5 AND AVG(r.Sentiment_Polarity) > 0.3 THEN 'Strong Alignment'
            WHEN p.Rating < 3.5 AND AVG(r.Sentiment_Polarity) < 0 THEN 'Strong Alignment'
            ELSE 'Misaligned'
        END as Alignment
    FROM Play_Store_Data_2 p
    LEFT JOIN User_Reviews_Data_2 r ON p.App = r.App
    WHERE r.App IS NOT NULL
    GROUP BY p.App
    HAVING COUNT(r.App) > 10
    ORDER BY ABS(p.Rating - AVG(r.Sentiment_Polarity)) DESC
    """
    return pd.read_sql_query(query, conn)

# Usage
alignment = compare_ratings_sentiment()
print(alignment.head(20))
```

### Recipe 3: Category-Level Sentiment Analysis
```python
def category_sentiment_analysis():
    query = """
    SELECT 
        p.Category,
        COUNT(DISTINCT p.App) as App_Count,
        ROUND(AVG(p.Rating), 2) as Avg_Rating,
        COUNT(r.App) as Review_Count,
        ROUND(AVG(r.Sentiment_Polarity), 4) as Avg_Polarity,
        ROUND(100.0 * SUM(CASE WHEN r.Sentiment = 'Positive' THEN 1 ELSE 0 END) / COUNT(r.App), 1) as Positive_Pct
    FROM Play_Store_Data_2 p
    LEFT JOIN User_Reviews_Data_2 r ON p.App = r.App
    GROUP BY p.Category
    HAVING COUNT(r.App) > 0
    ORDER BY Avg_Polarity DESC
    """
    return pd.read_sql_query(query, conn)

# Usage
cat_analysis = category_sentiment_analysis()
print(cat_analysis)
```

### Recipe 4: Identify Problematic Apps
```python
def find_problematic_apps(min_reviews=20, rating_threshold=3.0, polarity_threshold=-0.2):
    query = """
    SELECT 
        p.App,
        p.Category,
        p.Rating,
        COUNT(r.App) as Review_Count,
        ROUND(AVG(r.Sentiment_Polarity), 4) as Avg_Polarity,
        ROUND(100.0 * SUM(CASE WHEN r.Sentiment = 'Negative' THEN 1 ELSE 0 END) / COUNT(r.App), 1) as Negative_Pct
    FROM Play_Store_Data_2 p
    LEFT JOIN User_Reviews_Data_2 r ON p.App = r.App
    WHERE p.Rating < ? AND AVG(r.Sentiment_Polarity) < ?
    GROUP BY p.App
    HAVING COUNT(r.App) >= ?
    ORDER BY AVG_Polarity ASC
    """
    return pd.read_sql_query(query, conn, params=(rating_threshold, polarity_threshold, min_reviews))

# Usage
problems = find_problematic_apps()
print(f"Found {len(problems)} problematic apps")
print(problems)
```

### Recipe 5: Word Count & Review Length Analysis
```python
def review_characteristics():
    df = pd.read_sql_query("""
    SELECT 
        App,
        LENGTH(Translated_Review) as Review_Length,
        Sentiment,
        Sentiment_Polarity
    FROM User_Reviews_Data_2
    """, conn)
    
    df['Word_Count'] = df['Translated_Review'].str.split().str.len()
    
    summary = df.groupby('Sentiment').agg({
        'Review_Length': ['mean', 'median', 'std'],
        'Word_Count': ['mean', 'median', 'std']
    })
    
    return summary
```

---

## Data Exploration Patterns

### Pattern 1: Identify New vs Established Apps
```python
# Apps with few reviews (new)
new_apps = df_apps[df_apps['Reviews'] < 100]

# Apps with many reviews (established)
established_apps = df_apps[df_apps['Reviews'] > 100000]
```

### Pattern 2: Price Outlier Detection
```python
# Find unusually expensive apps
expensive = df_apps[df_apps['Type'] == 'Paid'].nlargest(10, 'Price')

# Compare free vs paid pricing
free_avg = df_apps[df_apps['Type'] == 'Free']['Price'].mean()
paid_avg = df_apps[df_apps['Type'] == 'Paid']['Price'].mean()
```

### Pattern 3: Rating Distribution Analysis
```python
# Apps with unusual ratings
high_rated = df_apps[df_apps['Rating'] >= 4.8]
low_rated = df_apps[df_apps['Rating'] < 2.0]
unrated = df_apps[df_apps['Rating'].isna()]
```

### Pattern 4: Sentiment Polarity Grouping
```python
# Highly positive reviews
very_positive = df_reviews[df_reviews['Sentiment_Polarity'] > 0.8]

# Highly negative reviews
very_negative = df_reviews[df_reviews['Sentiment_Polarity'] < -0.7]

# Neutral sentiment
neutral_sentiment = df_reviews[
    (df_reviews['Sentiment_Polarity'] > -0.1) & 
    (df_reviews['Sentiment_Polarity'] < 0.1)
]
```

---

## Performance Tips

### 1. Indexing
```sql
-- Create indexes for faster queries
CREATE INDEX idx_app ON Play_Store_Data_2(App);
CREATE INDEX idx_category ON Play_Store_Data_2(Category);
CREATE INDEX idx_sentiment ON User_Reviews_Data_2(Sentiment);
CREATE INDEX idx_polarity ON User_Reviews_Data_2(Sentiment_Polarity);
```

### 2. Batch Operations
```python
# Use chunks for large datasets
chunk_size = 1000
for i in range(0, len(df), chunk_size):
    chunk = df.iloc[i:i+chunk_size]
    # Process chunk
```

### 3. Query Caching
```python
# Cache results in memory
results_cache = {}

def query_with_cache(query_key, query):
    if query_key not in results_cache:
        results_cache[query_key] = pd.read_sql_query(query, conn)
    return results_cache[query_key]
```

---

## Validation Queries

### Verify Data Integrity
```sql
-- Check for NULL values
SELECT 
    'App' as Column, COUNT(*) - COUNT(App) as Null_Count FROM Play_Store_Data_2
UNION ALL
SELECT 'Rating', COUNT(*) - COUNT(Rating) FROM Play_Store_Data_2
UNION ALL
SELECT 'Sentiment', COUNT(*) - COUNT(Sentiment) FROM User_Reviews_Data_2;

-- Check for duplicates
SELECT COUNT(*) as Duplicate_Count FROM Play_Store_Data_2
WHERE App IN (
    SELECT App FROM Play_Store_Data_2 
    GROUP BY App HAVING COUNT(*) > 1
);

-- Verify foreign key relationship
SELECT COUNT(DISTINCT r.App) FROM User_Reviews_Data_2 r
WHERE r.App NOT IN (SELECT App FROM Play_Store_Data_2);
```

---

## Troubleshooting

### Issue 1: Connection Refused
**Solution**:
```python
import os
if os.path.exists(db_path):
    print("Database exists")
else:
    print("Database not found")
```

### Issue 2: Encoding Problems
**Solution**:
```python
conn = sqlite3.connect(db_path)
conn.execute('PRAGMA encoding = "UTF-8"')
```

### Issue 3: Memory Issues with Large Joins
**Solution**:
```python
# Use iterative loading
chunks = pd.read_sql_query(query, conn, chunksize=10000)
for chunk in chunks:
    process(chunk)
```

---

## Closing Connection
```python
conn.close()  # Always close when done
```

---

## Additional Resources

- SQLite Documentation: https://www.sqlite.org/docs.html
- Pandas SQL Reference: https://pandas.pydata.org/docs/user_guide/io.html
- Python sqlite3 Module: https://docs.python.org/3/library/sqlite3.html

---

**Last Updated**: November 15, 2025
**Status**: ✅ Ready for Use
