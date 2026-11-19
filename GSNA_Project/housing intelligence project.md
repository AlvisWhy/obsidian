```SQL
  

WITH communities AS (

  

SELECT *

FROM (

SELECT

community_id,

longitude,

latitude,

ROW_NUMBER() OVER (

PARTITION BY community_id

ORDER BY _ingested_at DESC

) AS rn

FROM housing_intelligence.processed.community_transform

WHERE

community_id IS NOT NULL

AND longitude IS NOT NULL

AND latitude IS NOT NULL

)

WHERE rn = 1

  

),

  

pois AS (

  

SELECT *

FROM (

SELECT

source_poi_id,

longitude,

latitude,

ROW_NUMBER() OVER (

PARTITION BY source_poi_id

ORDER BY _ingest_at DESC

) AS rn

FROM housing_intelligence.processed.dim_poi

WHERE

source_poi_id IS NOT NULL

AND longitude IS NOT NULL

AND latitude IS NOT NULL

)

WHERE rn = 1

  

),

  

dataset_stats AS (

  

SELECT

(SELECT COUNT(*) FROM communities) AS community_count,

(SELECT COUNT(*) FROM pois) AS poi_count

  

),

  

bounding_box_candidates AS (

  

SELECT

  

c.community_id,

p.source_poi_id,

  

c.latitude AS community_latitude,

c.longitude AS community_longitude,

  

p.latitude AS poi_latitude,

p.longitude AS poi_longitude

  

FROM communities c

  

INNER JOIN pois p

  

ON p.latitude BETWEEN

c.latitude - (3000 / 111320.0)

AND c.latitude + (3000 / 111320.0)

  

AND p.longitude BETWEEN

c.longitude - (

3000 / (

111320.0 * COS(RADIANS(c.latitude))

)

)

AND c.longitude + (

3000 / (

111320.0 * COS(RADIANS(c.latitude))

)

)

  

),

  

distance_calculated AS (

  

SELECT

  

*,

  

6371000 * 2 * ASIN(

SQRT(

LEAST(

1.0,

GREATEST(

0.0,

POWER(

SIN(

RADIANS(

poi_latitude - community_latitude

) / 2

),

2

)

+

COS(RADIANS(community_latitude))

* COS(RADIANS(poi_latitude))

* POWER(

SIN(

RADIANS(

poi_longitude - community_longitude

) / 2

),

2

)

)

)

)

) AS distance_m

  

FROM bounding_box_candidates

  

),

  

result_stats AS (

  

SELECT

  

COUNT(*) AS bounding_box_pair_count,

  

COUNT_IF(distance_m <= 3000)

AS actual_3km_pair_count,

  

COUNT_IF(distance_m > 3000)

AS false_positive_pair_count

  

FROM distance_calculated

  

)

  

SELECT

  

d.community_count,

  

d.poi_count,

  

d.community_count * d.poi_count

AS naive_pair_count,

  

r.bounding_box_pair_count,

  

r.actual_3km_pair_count,

  

r.false_positive_pair_count,

  

ROUND(

100.0 * (

1 - r.bounding_box_pair_count

/ (d.community_count * d.poi_count)

),

2

) AS candidate_reduction_pct,

  

ROUND(

100.0 * (

1 - r.actual_3km_pair_count

/ r.bounding_box_pair_count

),

2

) AS bbox_false_positive_pct,

  

ROUND(

100.0 * r.actual_3km_pair_count

/ r.bounding_box_pair_count,

2

) AS bbox_precision_pct

  

FROM dataset_stats d

CROSS JOIN result_stats r
```
community_count	poi_count	naive_pair_count	bounding_box_pair_count	actual_3km_pair_count	false_positive_pair_count	candidate_reduction_pct	bbox_false_positive_pct	bbox_precision_pct
16040	1263998	20274527920	364986972	293626069	71360903	98.2	19.55	80.45

I first applied a latitude/longitude-based Bounding Box filter to eliminate geographically irrelevant POIs befor
e calculating the exact Haversine distance. This reduced the theoretical candidate pairs from approximately 20.27 billion to 365 million, a 98.2% reduction. The remaining candidates were then filtered using the exact 3-kilometer distance condition. This primarily reduces pairwise comparisons and expensive distance calculations, rather than necessarily reducing the physical bytes scanned by the underlying storage.