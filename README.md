
1-1

```sql
SELECT 
    CASE 
        WHEN program_name = '우주떡집' THEN '1_흥행실패_종영(우주떡집)'
        WHEN program_name = '놀라운 토요일' THEN '2_저시청률_고버즈_생존(놀토)'
        WHEN program_name = '구기동 프렌즈' THEN '3_안정시청률_시즌2확정(구기동)'
    END AS cohort_group,
    program_name,
    COUNT(week_code) AS aired_weeks,
    ROUND(AVG(rating_household), 2) AS avg_rating_hh,
    ROUND(AVG(rating_2049), 2) AS avg_rating_2049,
    ROUND(AVG(viewer_posts), 0) AS avg_posts,
    ROUND(AVG(viewer_comments), 0) AS avg_comments,
    ROUND(AVG(viewer_video_views) / 10000, 1) AS avg_views_man
FROM `catholic-513905.tvNracoi.weekly_metrics`
WHERE channel = 'tvN'
  AND program_name IN ('우주떡집', '놀라운 토요일', '구기동 프렌즈')
GROUP BY cohort_group, program_name
ORDER BY cohort_group;
```


```
sql
WITH trend_3groups AS (
    SELECT 
        program_name,
        week_code,
        ROW_NUMBER() OVER (PARTITION BY program_name ORDER BY week_code) AS ep,
        rating_household AS curr_rating,
        LAG(rating_household) OVER (PARTITION BY program_name ORDER BY week_code) AS prev_rating,
        viewer_posts AS curr_posts,
        LAG(viewer_posts) OVER (PARTITION BY program_name ORDER BY week_code) AS prev_posts,
        viewer_video_views AS curr_views,
        LAG(viewer_video_views) OVER (PARTITION BY program_name ORDER BY week_code) AS prev_views
    FROM `catholic-513905.tvNracoi.weekly_metrics`
    WHERE channel = 'tvN'
      AND program_name IN ('우주떡집', '놀라운 토요일', '구기동 프렌즈')
)
SELECT 
    program_name,
    week_code,
    ep,
    ROUND(curr_rating, 2) AS rating,
    ROUND((curr_rating - prev_rating) / NULLIF(prev_rating, 0) * 100, 1) AS rating_wow_pct,
    curr_posts AS posts,
    ROUND((curr_posts - prev_posts) / NULLIF(prev_posts, 0) * 100, 1) AS posts_wow_pct,
    ROUND(curr_views / 10000, 1) AS views_man,
    ROUND((curr_views - prev_views) / NULLIF(prev_views, 0) * 100, 1) AS views_wow_pct
FROM trend_3groups
ORDER BY program_name, week_code;
```



1-3
```
sql
SELECT 
    program_name,
    COUNT(week_code) AS aired_weeks,
    ROUND(AVG(rating_household), 2) AS avg_rating,
    ROUND(AVG(viewer_posts / NULLIF(rating_household, 0)), 0) AS posts_per_rating_1pct,
    ROUND(AVG((viewer_video_views / 10000) / NULLIF(rating_household, 0)), 1) AS views_man_per_rating_1pct
FROM `catholic-513905.tvNracoi.weekly_metrics`
WHERE channel = 'tvN'
  AND program_name IN ('우주떡집', '놀라운 토요일', '구기동 프렌즈')
GROUP BY program_name
ORDER BY views_man_per_rating_1pct DESC;
```
