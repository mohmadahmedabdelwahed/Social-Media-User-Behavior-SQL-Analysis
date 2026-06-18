# Social-Media-User-Behavior-SQL-Analysis
SQL analysis of 2,000 social media users exploring usage patterns, mental health correlations, platform behavior, and engagement metrics using SSMS.
## Dataset Description:
This dataset contains behavioral and demographic data for 2,000 social media users collected through self-reported surveys. It covers a wide range of attributes including platform usage habits, engagement metrics, mental health indicators, commerce behavior, and personal demographics.

The dataset was sourced from Kaggle and contains 34 columns spanning 5 main categories:
1. Demographics.
2. Platform & Device Usage.
3. Engagement & Content.
4. Commerce & Advertising.
5. Mental Health & Wellbeing

### Data Columns:
user_id, age, gender, country, profession, primary_platform, platforms_used_count, preferred_device, peak_usage_time, daily_usage_hours, sessions_per_day, avg_session_duration_min, account_join_date, scroll_speed, notification_frequency, peak_usage_time, followers_count, following_count, posts_per_week, likes_given_per_day, comments_per_day, shares_per_day, dms_sent_per_day, preferred_content_type, primary_purpose, influencer_status, privacy_setting, ad_click_rate, purchased_via_social_media, monthly_spend_via_social_usd, self_reported_mental_health_score, sleep_disruption, screen_time_concern, mood_while_scrolling, takes_social_media_breaks.


## Tools used:
Microsoft SQL Server (SSMS)

## SQL Concepts Practiced:

🔹 Data Type Conversion

TRY_CAST to safely convert text columns to numeric types (INT, DECIMAL, DATE) without throwing errors on invalid values
ALTER TABLE ... ADD to create new cleaned columns with correct data types
UPDATE ... SET to populate cleaned columns from raw text fields


🔹 Aggregation Functions

COUNT(*) and COUNT(DISTINCT ...) for row and unique value counts
AVG() for calculating averages across numeric columns
SUM() for totaling values
MIN() and MAX() for range analysis
GROUP BY to aggregate data across categories


🔹 Conditional Aggregation

COUNT(CASE WHEN ... THEN 1 END) to count rows that meet a condition within a single query — used to show influencer vs non-influencer counts side by side per country
SUM(CASE WHEN ... THEN 1 ELSE 0 END) to count inconsistent rows in the data consistency check


🔹 CASE Statements

CASE WHEN ... THEN ... ELSE ... END for creating custom labels and segments
Used to build a usage segmentation column: Light / Moderate / Heavy / Addicted based on daily_usage_hours
Used inside aggregations for conditional counting and pivoting


🔹 Subqueries

Scalar subqueries inside WHERE to filter against a dynamically calculated value (e.g. users above the overall average usage)
Subqueries inside SELECT to calculate a single value used in a ratio expression


🔹 CTEs (Common Table Expressions)

Single CTEs to pre-aggregate data before applying window functions
Multi-step CTEs (WITH cte AS (...), cte2 AS (...)) to chain logic across multiple steps
CTEs used to isolate ranking logic before final filtering


🔹 Window Functions

ROW_NUMBER() OVER(PARTITION BY ... ORDER BY ...) to rank rows within groups and return only the top result per group
DENSE_RANK() OVER(PARTITION BY ... ORDER BY ...) to rank with no gaps, used for platform-level content type ranking and dual-metric profession ranking
Window functions applied over aggregated CTEs rather than raw rows


🔹 Date Functions

YEAR() to extract the year from a date column
TRY_CAST(... AS DATE) to convert text date fields before applying date functions
Filtering rows by year using YEAR(...) < 2023


🔹 Joins & Set Logic

Implicit filtering using correlated subqueries as an alternative to joins
Self-contained queries using CTEs instead of temp tables or joins


🔹 Data Consistency & Validation

Computed column comparison to detect mismatches between two derived values
Using CASE inside SUM to count inconsistent rows as a data quality check
Ratio comparison between avg_session_duration_min × sessions_per_day and daily_usage_hours × 60
