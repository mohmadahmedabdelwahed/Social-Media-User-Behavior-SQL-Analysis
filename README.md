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


## Analysis Steps Performed:
-- Q1: How many users are in the dataset?
``sql
SELECT 
	COUNT(DISTINCT user_id)
FROM social_media_user_behavior
;
``
-- A1: 2000 users

-- Q2: What is the average daily usage hours across all users?

-- Add a new column with the correct data type 
```sql
ALTER TABLE social_media_user_behavior
ADD daily_usage_hours_clean DECIMAL (10,1)
;

UPDATE  social_media_user_behavior
SET daily_usage_hours_clean = TRY_CAST(daily_usage_hours AS DECIMAL (10,1)) 
;
```
-- Calculate the average
```sql
SELECT 
	AVG(daily_usage_hours_clean) AS avg_daily_usage_hours
FROM social_media_user_behavior
;
```
-- A2: the answer is 2.990650 hrs


-- Q3: Which primary platform is most commonly used?
```sql
SELECT 
	primary_platform,
	COUNT(*) AS number_of_use
FROM social_media_user_behavior
GROUP BY primary_platform
ORDER BY number_of_use DESC
;
```
-- A3: instagram

-- Q4: How many male vs female users are there?
```sql
SELECT 
	gender, 
	COUNT(*) AS total_num 
FROM social_media_user_behavior
WHERE gender = 'Male' OR gender ='Female'
GROUP BY gender
;
```
-- A4: male: 922 and female: 971


-- Q5: What is the average, minimum, and maximum age of the users in the dataset?
-- Add a new column with the correct data type 
```sql
ALTER TABLE social_media_user_behavior
ADD age_clean INT 
;

UPDATE  social_media_user_behavior
SET age_clean = TRY_CAST(age AS INT) 
;
```
-- Calculate the average, min, max
```sql
SELECT 
	AVG(age_clean) AS avg_age,
	MAX(age_clean) AS max_age,
	MIN(age_clean) AS min_age
FROM social_media_user_behavior
;
```
-- A5: avg is 26, max is 57, min is 13

-- Q6: List each unique preferred_device and the number of users who prefer it, ordered from most common to least common.
```sql
SELECT 
	preferred_device,
	COUNT(*) AS total_num 
FROM social_media_user_behavior
GROUP BY preferred_device
ORDER BY total_num DESC
;
```
-- A6: Most common is smartphones


-- Q7: What is the most common peak usage time per country?
```sql
WITH cte AS 
(
SELECT 
	peak_usage_time,
	country,
	COUNT(*) AS total_num 
FROM social_media_user_behavior
GROUP BY peak_usage_time, country
),
cte2 AS 
(

SELECT 
	*,
	ROW_NUMBER() OVER(PARTITION BY country ORDER BY total_num DESC) as rank_use
FROM cte 
)

SELECT 
	*
FROM cte2
WHERE rank_use = 1
;

```
-- Q8: Which users have a followers-to-following ratio greater than 2?
```sql
ALTER TABLE social_media_user_behavior
ADD followers_count_clean INT
;

ALTER TABLE social_media_user_behavior
ADD Following_count_clean INT
;

UPDATE social_media_user_behavior
SET followers_count_clean = TRY_CAST(followers_count AS INT)
;

UPDATE social_media_user_behavior
SET Following_count_clean = TRY_CAST(following_count AS INT)
;

SELECT 
	user_id,
	CAST(followers_count_clean AS DECIMAL(10,1)) / CAST (Following_count_clean AS DECIMAL (10,1))
FROM social_media_user_behavior
WHERE CAST(followers_count_clean AS DECIMAL(10,1)) / CAST (Following_count_clean AS DECIMAL (10,1)) > 2
;

```
-- Q9: Which profession spends the most average daily hours on social media?
```sql
SELECT 
	profession,
	AVG(daily_usage_hours_clean) AS avg_usage
FROM social_media_user_behavior
GROUP BY profession
ORDER BY avg_usage DESC
```
-- Q10: What is the preferred device for users whose primary platform is TikTok?
```sql
SELECT 
	preferred_device,
	COUNT(*) AS total_num
FROM social_media_user_behavior
WHERE primary_platform = 'TikTok'
GROUP BY preferred_device
ORDER BY total_num DESC
;
```
-- Q11: What is the average number of likes, comments, and shares given per day?
```sql
SELECT 
	AVG(TRY_CAST(likes_given_per_day AS INT)) AS avg_likes,
	AVG(TRY_CAST(comments_per_day AS INT)) AS avg_comments,
	AVG(TRY_CAST(shares_per_day AS INT)) AS avg_shares
FROM social_media_user_behavior
;
```
-- Q12: Calculate the average daily_usage_hours for each primary_platform
```sql
SELECT 
	primary_platform,
	AVG(daily_usage_hours_clean) AS avg_hours
FROM social_media_user_behavior
GROUP BY primary_platform
;
```

-- Q13: Find the average self_reported_mental_health_score for users who take social media breaks versus those who do not (takes_social_media_breaks).

```sql

ALTER TABLE social_media_user_behavior
ADD self_reported_mental_health_score_clean DECIMAL (10,2)
;

UPDATE social_media_user_behavior
SET self_reported_mental_health_score_clean = TRY_CAST(self_reported_mental_health_score AS DECIMAL(10,2))
;

SELECT 
	takes_social_media_breaks,
	AVG(self_reported_mental_health_score_clean) AS avg_mental_health_score
FROM social_media_user_behavior
GROUP BY takes_social_media_breaks
;
```
-- Q14: Calculate the average daily_usage_hours grouped by peak_usage_time. Which time slot indicates the highest average usage?
```sql
SELECT 
	peak_usage_time,
	AVG(daily_usage_hours_clean) AS avg_use
FROM social_media_user_behavior
GROUP BY peak_usage_time
ORDER BY avg_use DESC
;

```
--Q15: Find the average self_reported_mental_health_score grouped by sleep_disruption level. What pattern do you notice?
```sql
SELECT
	sleep_disruption,
	AVG(self_reported_mental_health_score_clean) AS avg_mental_health
FROM social_media_user_behavior
GROUP BY sleep_disruption
ORDER BY avg_mental_health DESC
;
```
-- Q16: For each country, count how many users are influencers (influencer_status = 'Yes') vs non-influencers. Show both counts side by side.

```sql
SELECT 
	country,
	COUNT(CASE WHEN influencer_status ='Yes' THEN 1 END) AS influncers_count,
	COUNT(CASE WHEN influencer_status ='No' THEN 1 END) AS standard_count
FROM social_media_user_behavior
GROUP BY country
;
```
-- Q17: What is the most common preferred_content_type for each primary_platform
```sql
WITH cte AS 
(
SELECT 
	primary_platform,
	preferred_content_type,
	COUNT(*) AS	total_usage,
	DENSE_RANK() OVER(PARTITION BY primary_platform ORDER BY COUNT(*) DESC) as ORD
FROM social_media_user_behavior
GROUP BY primary_platform, preferred_content_type
)

SELECT 
	*	
FROM cte 
WHERE ORD = 1
;
```

-- Q18: List users who have more following_count than followers_count (i.e., following more than they're followed). What percentage of the total dataset do they represent?
```sql

SELECT 
		TRY_CAST((SELECT 
					COUNT(*)
					FROM social_media_user_behavior
						WHERE Following_count_clean > followers_count_clean) AS DECIMAL(10,2))/ TRY_CAST(COUNT(*) AS DECIMAL(10,2))

FROM social_media_user_behavior
;
```
-- Q19: Find the top 10 users by ad_click_rate who have NOT purchased via social media (purchased_via_social_media = 'No'). What platforms do they use?
```sql
SELECT 
	TOP 10 user_id,
	primary_platform
FROM social_media_user_behavior 
WHERE purchased_via_social_media = 'No'
ORDER BY ad_click_rate DESC
;
```
-- Q20: count how many accounts were created each year. Which year had the most sign-ups?
```sql
SELECT 
	 YEAR (TRY_CAST(account_join_date AS DATE)) AS account_join_year,
	 COUNT(*) AS total_accounts
FROM social_media_user_behavior
GROUP BY  YEAR (TRY_CAST(account_join_date AS DATE))
ORDER BY total_accounts DESC
;
```
-- Q21: Find users who joined before 2023 and still have daily_usage_hours above the overall average.
```sql
SELECT 
	user_id
FROM social_media_user_behavior
WHERE YEAR (TRY_CAST(account_join_date AS DATE)) < 2023 
	AND daily_usage_hours_clean > (SELECT AVG(daily_usage_hours_clean) FROM social_media_user_behavior)
	;
```
-- Q22: Calculate the average monthly_spend_via_social_usd for each level of ad_click_rate (rounded to one decimal place). Is there a noticeable trend?
```sql
SELECT
	ROUND(TRY_CAST(ad_click_rate AS DECIMAL(10,2)),2) AS ad_click_rate,
	AVG(TRY_CAST(monthly_spend_via_social_usd AS DECIMAL(10,2))) AS avg_spend
FROM social_media_user_behavior
GROUP BY ad_click_rate
ORDER BY avg_spend DESC, ad_click_rate DESC
;
```
-- Q23: Influencer Impact: Compare the average followers_count for users identified as "Influencers" versus "Non-influencers" (influencer_status).
```sql
SELECT 
	CASE WHEN influencer_status ='No' THEN 'normal_user' ELSE 'Influncer' END AS status,
	AVG(followers_count_clean) AS avg_followers_count
FROM social_media_user_behavior
GROUP BY 
	CASE WHEN influencer_status ='No' THEN 'normal_user' ELSE 'Influncer' END
;
```
-- Q24: High Engagement Segmentation: Create a query that categorizes users as "High Engagement" if their daily_usage_hours is greater than 4.0, and "Standard" otherwise. Then, calculate the average self_reported_mental_health_score for these two segments.
```sql
SELECT 
	CASE WHEN 
				daily_usage_hours_clean > 4 THEN 'High Engagement' 
				ELSE 'Standard'
				END AS status,
	AVG(self_reported_mental_health_score_clean) AS avg_self_mental_health

FROM social_media_user_behavior
GROUP BY 
			CASE WHEN 
				daily_usage_hours_clean > 4 THEN 'High Engagement' 
				ELSE 'Standard'
				END
;
```
-- Q25: Privacy vs. Platform: Determine which privacy_setting is most common for each primary_platform
```sql
WITH cte AS 
(
SELECT 
	primary_platform,
	privacy_setting,
	COUNT(*) AS total_num,
	DENSE_RANK()OVER(PARTITION BY primary_platform ORDER BY COUNT(*) DESC) AS rank_ord
FROM social_media_user_behavior
GROUP BY primary_platform, privacy_setting 
)

SELECT 
	*
FROM cte
WHERE  rank_ord = 1
;
```
-- Q26: Which users have more than 10 sessions per day and an average session duration above 15 minutes?
```sql
SELECT 
	user_id
FROM social_media_user_behavior
WHERE	
		TRY_CAST(sessions_per_day AS INT) > 10 AND 
		TRY_CAST(avg_session_duration_min AS DECIMAL(10,2)) > 15
;
```
-- Q27:  Which users are active on more than 3 platforms, and how does their daily usage compare to single-platform users?
```sql
SELECT 
	(SELECT 
	AVG(daily_usage_hours_clean)
	FROM social_media_user_behavior
	WHERE TRY_CAST(platforms_used_count AS INT) = 1) AS single_platform_avg,

	(SELECT 
	AVG(daily_usage_hours_clean)
	FROM social_media_user_behavior
	WHERE TRY_CAST(platforms_used_count AS INT) > 3) AS more_than_3_avg
FROM social_media_user_behavior
;
```

-- Q28: Which users have the highest engagement rate (likes + comments + shares per post)?
```sql
SELECT 
	TOP 10 user_id,
	TRY_CAST(likes_given_per_day AS INT) + TRY_CAST(comments_per_day AS INT) + TRY_CAST(shares_per_day AS INT) AS engage_rate
FROM social_media_user_behavior
ORDER BY engage_rate DESC
;
```
--Q29: Rank users within each primary_platform by followers_count using DENSE_RANK. Return the top 3 per platform.
```sql
WITH cte AS 
(
SELECT 
	primary_platform,
	user_id,
	followers_count_clean,
	DENSE_RANK() OVER(PARTITION BY primary_platform ORDER BY followers_count_clean DESC) AS ord
FROM social_media_user_behavior
)

SELECT *
FROM cte 
WHERE ord <= 3
;
```
-- Q30: For each user, calculate the difference between their daily_usage_hours and the average daily_usage_hours of users in the same country.

```sql
WITH CTE as 
(
SELECT 
	AVG(daily_usage_hours_clean) AS avg_use, 
	country 
FROM social_media_user_behavior 
GROUP BY country
)

SELECT
	t1.user_id,
	(t1.daily_usage_hours_clean - t2.avg_use) AS deviation_from_country_avg
FROM social_media_user_behavior AS t1
LEFT JOIN CTE  AS t2
ON t1.country = t2.country
;
```
-- Q31: Using LAG or LEAD (if data is ordered by account_join_date), find how many days passed between consecutive account creation dates within each platform.
```
WITH cte AS 
(
SELECT
	primary_platform,
	TRY_CAST(account_join_date AS DATE) AS actual_date,
	LEAD(TRY_CAST(account_join_date AS DATE),1) OVER(PARTITION BY primary_platform ORDER BY TRY_CAST(account_join_date AS DATE) ASC) AS next_date
FROM social_media_user_behavior
)

SELECT
	primary_platform,
	actual_date,
	next_date,
	DATEDIFF(day, actual_date, next_date) AS diff_bet_dates 
FROM cte
;

```

-- Q32: find users whose primary platform avg_click_rate is above the the overall_avg of all platofrms

```sql
WITH cte AS
(
SELECT 
	primary_platform,
	AVG(TRY_CAST(ad_click_rate AS DECIMAL(10,3))) AS platform_avg
FROM social_media_user_behavior
GROUP BY primary_platform
HAVING AVG(TRY_CAST(ad_click_rate AS DECIMAL(10,3))) > 
					(SELECT 
					AVG(TRY_CAST(ad_click_rate AS DECIMAL(10,3)))
					FROM social_media_user_behavior)

)

SELECT 
	t1.user_id
FROM social_media_user_behavior AS t1
JOIN cte AS t2
ON t1.primary_platform = t2.primary_platform
;
```
-- Q33: Find the profession where users have both the highest average posts_per_week AND the highest average likes_given_per_day.
```sql
WITH cte AS
(
SELECT 
	profession,
	AVG(TRY_CAST(posts_per_week AS INT)) AS avg_posty,
	AVG(TRY_CAST(likes_given_per_day AS INT)) AS avg_likes,
	DENSE_RANK()OVER(ORDER BY AVG(TRY_CAST(posts_per_week AS INT)) DESC) AS post_rank,
	DENSE_RANK()OVER(ORDER BY AVG(TRY_CAST(likes_given_per_day AS INT)) DESC) AS likes_rank
FROM social_media_user_behavior
GROUP BY profession
)
SELECT 
	*
FROM cte 
WHERE post_rank = 1 AND likes_rank = 1
;
```

--Q34: find total number of users and their avg_mental_health_score for each usage category
```sql
SELECT 
	CASE WHEN daily_usage_hours_clean < 1 THEN 'Light'
		 WHEN daily_usage_hours_clean < 3 THEN 'Moderate'
		 WHEN daily_usage_hours_clean < 5 THEN 'Heavy'
		 ELSE 'Addicted' END AS status,
	COUNT(*) AS total_num,
	AVG(self_reported_mental_health_score_clean) AS avg_mental_health
FROM social_media_user_behavior
GROUP BY 
		CASE WHEN daily_usage_hours_clean < 1 THEN 'Light'
		 WHEN daily_usage_hours_clean < 3 THEN 'Moderate'
		 WHEN daily_usage_hours_clean < 5 THEN 'Heavy'
		 ELSE 'Addicted' END
;
```

-- Q35: Is there a relationship between platforms_used_count and daily_usage_hours
```sql
SELECT 
	platforms_used_count,
	AVG(daily_usage_hours_clean) AS avg_use
FROM social_media_user_behavior
GROUP BY platforms_used_count
ORDER BY avg_use DESC
;
```
-- Q36: the relationship bet purpose and number of users who have sever impact in sleep disruption
```sql
SELECT 
	primary_purpose,
	COUNT(*) AS total_use
FROM social_media_user_behavior
WHERE sleep_disruption = 'Severe impact'
GROUP BY primary_purpose
ORDER BY total_use DESC
;
```
-- Q37:Find users whose avg_session_duration_min × sessions_per_day doesn't match their daily_usage_hours × 60 (i.e., potential data inconsistency)
```sql
WITH cte AS
(
SELECT 
	(daily_usage_hours_clean * 60) AS table_use,
	TRY_CAST(avg_session_duration_min AS DECIMAL(10,2)) * TRY_CAST(sessions_per_day AS INT) AS me_use
FROM social_media_user_behavior
)

SELECT 
	SUM(CASE WHEN table_use <> me_use THEN 1 ELSE 0 END) AS check_count
FROM cte 
;
```
