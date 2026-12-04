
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


```sql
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
```sql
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




# 2단계
## 2-1

```sql
SELECT 
    channel,
    program_name,
    COUNT(week_code) AS aired_weeks,
    MIN(week_code) AS first_week,
    MAX(week_code) AS last_week,
    ROUND(AVG(rating_household), 2) AS avg_rating,
    ROUND(AVG(viewer_posts), 0) AS avg_posts,
    ROUND(AVG(viewer_video_views) / 10000, 1) AS avg_views_man,
    ROUND(AVG(viewer_posts / NULLIF(rating_household, 0)), 0) AS posts_per_rating,
    ROUND(AVG((viewer_video_views / 10000) / NULLIF(rating_household, 0)), 1) AS views_man_per_rating
FROM `catholic-513905.tvNracoi.weekly_metrics`
WHERE channel IN ('JTBC', 'MBN', 'TV CHOSUN', '채널A')
  AND rating_household >= 0.5
  AND program_name NOT IN (
      -- [1] 고정 회차 드라마 완전 제외
      '샤이닝', '러브미', '닥터신', '아기가 생겼어요', '나의 해방일지', '날아올라라 나비',
      -- [2] 저비용 교양·다큐·시사·건강정보·상담 제외
      '나는 자연인이다', '휴먼다큐 사노라면', '천기누설', '김주하의 데이앤나잇',
      '* 알토란', '엄지의 제왕', '판도라', '바디인사이트', '팩트로 지킨다 건강 히어로',
      '경제사모임', '식객 허영만의 백반기행', '모던 인물사 미스터.리', '퍼펙트 라이프',
      '왕은 무얼 자셨는가', '이제 만나러 갑니다', '타임슬립 천일야사', '강철지구',
      '속풀이쇼 동치미', '개와 늑대의 시간 시즌2', '요즘 육아 금쪽같은 내 새끼',
      '아빠하고 나하고', '남의 집 귀한 가족',
      -- [3] 트롯·음악 스페셜 제외
      '미스트롯4 미공개 스페셜', 'K트롯 진선미 환상의 무대', '미스트롯4 트롯 여왕 연대기',
      '나이야가라', '트롯 키친 달리는 디너쇼',
      -- [4] 외부 법적 분쟁 및 전년도 시즌 정상 완결작 제외
      '최강야구', '뭉쳐야 찬다 4', '뛰어야 산다2'
  )
  AND program_name IN (
      -- 생존·시즌연장군 (8개)
      '아는 형님', '연애전쟁', '전현무계획3', '디스이즈 현무로드',
      '신랑수업2', '야구여왕 시즌2', '야구여왕', '하트시그널5',
      -- 순수 부진·단기종영군 (9개)
      '예스맨', '혼자는 못해', '당일배송 우리집', '천하제빵 : 베이크 유어 드림',
      'X의 사생활', '생존왕 2', '석삼플레이 시즌1', '셰프와 사냥꾼', '집을 바꿀 순 없잖아'
  )
GROUP BY channel, program_name
HAVING AVG(rating_household) < 2.0
   AND COUNT(week_code) >= 4
ORDER BY channel, aired_weeks DESC, avg_rating DESC; 
```

## 2-2

```sql
WITH competitor_variety AS (
    SELECT 
        channel,
        program_name,
        COUNT(week_code) AS aired_weeks,
        MAX(week_code) AS last_week,
        ROUND(AVG(rating_household), 2) AS avg_rating,
        ROUND(AVG(viewer_posts / NULLIF(rating_household, 0)), 0) AS posts_per_rating,
        ROUND(AVG((viewer_video_views / 10000) / NULLIF(rating_household, 0)), 1) AS views_man_per_rating
    FROM `catholic-513905.tvNracoi.weekly_metrics`
    WHERE channel IN ('JTBC', 'MBN', 'TV CHOSUN', '채널A')
      AND rating_household >= 0.5
      AND program_name IN (
          -- 2-1에서 최종 확정된 순수 경쟁 예능 17개
          '아는 형님', '연애전쟁', '전현무계획3', '디스이즈 현무로드',
          '신랑수업2', '야구여왕 시즌2', '야구여왕', '하트시그널5',
          '예스맨', '혼자는 못해', '당일배송 우리집', '천하제빵 : 베이크 유어 드림',
          'X의 사생활', '생존왕 2', '석삼플레이 시즌1', '셰프와 사냥꾼', '집을 바꿀 순 없잖아'
      )
    GROUP BY channel, program_name
    HAVING AVG(rating_household) < 2.0
       AND COUNT(week_code) >= 4
),
labeled AS (
    SELECT 
        *,
        CASE 
            WHEN aired_weeks >= 12 OR last_week >= 202642 OR program_name IN ('야구여왕', '하트시그널5') THEN '1_생존_및_시즌연장군'
            ELSE '2_순수_부진단기종영군'
        END AS survival_status
    FROM competitor_variety
)
SELECT DISTINCT
    channel,
    survival_status,
    COUNT(*) OVER (PARTITION BY channel, survival_status) AS program_cnt,
    ROUND(PERCENTILE_CONT(posts_per_rating, 0.25) OVER (PARTITION BY channel, survival_status), 0) AS posts_Q1_25pct,
    ROUND(PERCENTILE_CONT(posts_per_rating, 0.50) OVER (PARTITION BY channel, survival_status), 0) AS posts_median_50pct,
    ROUND(PERCENTILE_CONT(posts_per_rating, 0.75) OVER (PARTITION BY channel, survival_status), 0) AS posts_Q3_75pct,
    ROUND(PERCENTILE_CONT(views_man_per_rating, 0.25) OVER (PARTITION BY channel, survival_status), 1) AS views_Q1_25pct,
    ROUND(PERCENTILE_CONT(views_man_per_rating, 0.50) OVER (PARTITION BY channel, survival_status), 1) AS views_median_50pct,
    ROUND(PERCENTILE_CONT(views_man_per_rating, 0.75) OVER (PARTITION BY channel, survival_status), 1) AS views_Q3_75pct
FROM labeled
ORDER BY channel, survival_status;
```


## 2-3


```sql
WITH tvn_low_rating_variety AS (
    SELECT 
        program_name,
        COUNT(week_code) AS aired_weeks,
        MIN(week_code) AS first_week,
        MAX(week_code) AS last_week,
        ROUND(AVG(rating_household), 2) AS avg_rating,
        ROUND(AVG(viewer_posts / NULLIF(rating_household, 0)), 0) AS posts_per_rating,
        ROUND(AVG((viewer_video_views / 10000) / NULLIF(rating_household, 0)), 1) AS views_man_per_rating
    FROM `catholic-513905.tvNracoi.weekly_metrics`
    WHERE channel = 'tvN'
      AND rating_household >= 0.5
      AND program_name NOT IN (
          -- [기본 제외] 고정 회차 드라마 & 교양·강연 제외
          '우주를 줄게', '친애하는 X', '파친코 시즌2',
          '벌거벗은 세계사', '잡학자들', '김창옥쇼4'
      )
    GROUP BY program_name
    HAVING AVG(rating_household) < 2.0
       AND COUNT(week_code) >= 4
)
SELECT 
    -- [구분 라벨] 본 검증 대상 vs 결과창 표시용 제외 대상(회차고정 프로젝트/스핀오프) 분리
    CASE 
        WHEN program_name IN ('방과후 태리쌤', '놀라운 목요일', '십오야 골든벨', '스트릿 레스토랑 파이터') 
            THEN '3_참고표시(회차고정_프로젝트/스핀오프)'
        WHEN aired_weeks >= 12 OR last_week >= 202642 
            THEN '1_본검증_실제생존유지'
        ELSE '2_본검증_실제부진종영'
    END AS program_category,
    program_name,
    aired_weeks,
    avg_rating,
    posts_per_rating,
    views_man_per_rating,
    -- [기준선 판정] 회차고정 4개는 계산/판정에서 배제하고 참고 설명만 표기
    CASE 
        WHEN program_name IN ('방과후 태리쌤', '놀라운 목요일', '십오야 골든벨', '스트릿 레스토랑 파이터') 
            THEN 'ℹ️ [검증제외] 회차 고정 프로젝트·스핀오프'
        WHEN posts_per_rating >= 205 OR views_man_per_rating >= 80.0 
            THEN '🛡️ 생존 방어권 (타사 생존군 중앙값 이상)'
        WHEN views_man_per_rating <= 43.0 AND posts_per_rating < 205 
            THEN '🚨 부진 종영 위험권 (타사 부진군 75% 구간 이하)'
        ELSE '⚠️ 경계 구간 (조회수·게시글 불균형)'
    END AS quartile_diagnosis
FROM tvn_low_rating_variety
ORDER BY program_category, views_man_per_rating DESC;
```


# 3단계
# 3-1
```sql
WITH weekly_with_wow AS (
    SELECT 
        program_name,
        week_code,
        ROUND(rating_household, 2) AS rating,
        ROUND(viewer_posts / NULLIF(rating_household, 0), 0) AS posts_per_rating,
        ROUND((viewer_video_views / 10000) / NULLIF(rating_household, 0), 1) AS views_man_per_rating,
        ROUND((viewer_posts - LAG(viewer_posts) OVER (PARTITION BY program_name ORDER BY week_code)) 
              / NULLIF(LAG(viewer_posts) OVER (PARTITION BY program_name ORDER BY week_code), 0) * 100, 1) AS posts_wow_pct,
        ROUND((viewer_video_views - LAG(viewer_video_views) OVER (PARTITION BY program_name ORDER BY week_code)) 
              / NULLIF(LAG(viewer_video_views) OVER (PARTITION BY program_name ORDER BY week_code), 0) * 100, 1) AS views_wow_pct
    FROM `catholic-513905.tvNracoi.weekly_metrics`
    WHERE channel = 'tvN'
      AND rating_household >= 0.5
      AND program_name NOT IN (
          -- 드라마 제외 (44주차 신작 2개 추가)
          '우주를 줄게', '친애하는 X', '파친코 시즌2', '100일의 거짓말', '나의 유죄인간',
          -- 교양·강연 및 회차고정 스핀오프 제외
          '벌거벗은 세계사', '잡학자들', '김창옥쇼4', '십오야 골든벨'
      )
)
SELECT 
    program_name,
    week_code,
    rating,
    posts_per_rating,
    views_man_per_rating,
    posts_wow_pct,
    views_wow_pct,
    CASE 
        WHEN rating >= 2.0 THEN '✅ 안정권 (TV 시청률 자체 방어)'
        WHEN rating < 2.0 AND (posts_per_rating >= 205 OR views_man_per_rating >= 80.0) THEN '🛡️ 버즈 방어 생존권 (디지털 화제성으로 저시청률 상쇄)'
        WHEN rating < 2.0 AND views_man_per_rating <= 43.0 AND posts_per_rating < 205 THEN '🚨 위험 경보 (타사 부진종영 75% 구간 진입 - 긴급 개입 필요)'
        ELSE '⚠️ 주의 관찰 (경계 구간 / 전주 대비 추이 모니터링)'
    END AS early_warning_status
FROM weekly_with_wow
WHERE week_code = 202644
ORDER BY rating ASC;

```

## 3-2

```sql
WITH uju_weekly AS (
    SELECT 
        program_name,
        week_code,
        ROW_NUMBER() OVER (ORDER BY week_code) AS ep,
        ROUND(rating_household, 2) AS rating,
        ROUND(viewer_posts / NULLIF(rating_household, 0), 0) AS posts_per_rating,
        ROUND((viewer_video_views / 10000) / NULLIF(rating_household, 0), 1) AS views_man_per_rating
    FROM `catholic-513905.tvNracoi.weekly_metrics`
    WHERE channel = 'tvN'
      AND program_name = '우주떡집'
)
SELECT 
    program_name,
    week_code,
    ep,
    rating,
    posts_per_rating,
    views_man_per_rating,
    CASE 
        WHEN rating >= 2.0 
            THEN '✅ 안정권 (시청률 2.0% 이상 자체 방어)'
        WHEN posts_per_rating >= 205 OR views_man_per_rating >= 80.0 
            THEN '🛡️ 버즈 방어 (저시청률이나 디지털 화제성으로 생존 가능)'
        WHEN views_man_per_rating <= 43.0 AND posts_per_rating < 205 
            THEN '🚨 위험 경보 (버즈·시청률 동반 미달 - 긴급 개입 필요)'
        ELSE '⚠️ 주의 경계 (지표 불균형 - 감성·여론 정밀 점검)'
    END AS early_warning_status
FROM uju_weekly
ORDER BY week_code;
```

