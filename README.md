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
