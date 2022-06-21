### Circ Totals

Count up all circ transactions by date, broken out by transaction type

```sql
SELECT
t.transaction_gmt::DATE AS "date"
,COUNT(t.id) FILTER(WHERE t.op_code = 'o') AS checkouts
,COUNT(t.id) FILTER(WHERE t.op_code = 'i') AS checkins
,COUNT(t.id) FILTER(WHERE t.op_code = 'r') AS renewals
,COUNT(t.id) FILTER(WHERE t.op_code = 'f') AS filled_holds
,COUNT(t.id) FILTER(WHERE t.op_code ~ 'n|h') AS holds_placed
,COUNT(t.id) FILTER(WHERE t.op_code = 'u') AS use_count
,COUNT(t.id) FILTER(WHERE t.op_code = 'b') AS bookings

FROM
sierra_view.circ_trans t

GROUP BY 1
ORDER BY 1
```
    
#### Output    
| date | checkouts | checkins | renewals | filled_holds | holds_placed | use_count | bookings |
| ---- | --------- | -------- | -------- | ------------ | ------------ | --------- | -------- |
| 2022-04-13 | 9127 | 8178 | 709 | 2676 | 2588 | 26 | 0|
| 2022-04-14 | 25134 | 25525 | 22776 | 7854 | 6483 | 101 | 0|
| 2022-04-15 | 23171 | 21945 | 4960 | 6491 | 5395 | 36 | 0|
| 2022-04-16 | 24459 | 24423 | 1402 | 5598 | 5379 | 49 | 0|
| 2022-04-17 | 1081 |1965 | 32527 | 123 | 4253 | 0 | 0|
| 2022-04-18 | 24 |626 | 16987 | 6 | 4971 | 0 | 0|
| 2022-04-19 | 35486 | 41039 | 16250 | 6327 | 7588 | 196 | 0|
| 2022-04-20 | 26919 | 29142 | 13980 | 6114 | 5013 | 125 | 0|


### Daily hold totals

Provides a current snapshot of the number items on hold for, in transit to or on the holdshelf at each location
```sql
SELECT
to_char(NOW(),'YYYY-MM-DD') AS "date",
l.name AS library,
CASE
	WHEN h.status = '0' THEN 'on hold'
	WHEN h.status = 't' THEN 'in transit'
	ELSE 'on holdshelf'
END AS status,
COUNT(h.id) AS total

FROM sierra_view.hold h
JOIN sierra_view.location_myuser l
--the first three characters of our location codes designate the building
--by joining on those three alone we can pull the building name from the location_myuser table as opposed to building/pickup_location
ON SUBSTRING(h.pickup_location_code,1,3) = l.code

GROUP BY 1,2,3
ORDER BY 2,3
```

#### Output    
| date | library| status | total |
| ---- | -------| ------ | ----- |
| 2022-06-21 | ACTON/WEST | in transit | 27 |
| 2022-06-21 | ACTON/WEST | on hold | 28 |
| 2022-06-21 | ACTON/WEST | on holdshelf | 9 |
| 2022-06-21 | ARLINGTON | in transit | 1005 |
| 2022-06-21 | ARLINGTON | on hold | 3008 |
| 2022-06-21 | ARLINGTON | on holdshelf | 1029 |

### Daily patron totals

Provides counts of the number of unique patrons who checked out items each day and the avg number of items checked out per patron
```sql
SELECT
TO_CHAR(c.transaction_gmt, 'MM-DD-YY') AS "date",
l.name AS library,
COUNT(DISTINCT c.id) AS checked_out_items,
COUNT(DISTINCT c.patron_record_id) AS unique_patron_total,
--Coalesce and NULLIF functions used to avoid issues with null values and divide by zero errors
COALESCE(ROUND(COUNT(DISTINCT c.id)::NUMERIC/NULLIF(COUNT(DISTINCT c.patron_record_id),0),2),0) AS avg_checkouts_per_patron

FROM
sierra_view.circ_trans c
JOIN
sierra_view.statistic_group_myuser s
ON
c.stat_group_code_num = s.code
JOIN
sierra_view.location_myuser l
ON
s.location_code = l.code

WHERE
c.op_code = 'o'
GROUP BY 1,2
ORDER BY 1,2
```

#### Output    
| date | library | checked_out_items | unique_patron_total | avg_checkouts_per_patron |
| ---- | ------- | ----------------- | ------------------- | ------------------------ |
| 05-16-22 | ACTON | 137 | 52 | 2.63 |
| 05-16-22 | ARLINGTON | 382 | 104 | 3.67 |
| 05-16-22 | ASHLAND | 103 | 24 | 4.29 |
| 05-16-22 | BEDFORD | 168 | 43 | 3.91 |


### High Demand Holds

Reproduces the High Demand Holds Report for a specified pickup location
```sql
SELECT
  b.best_title AS title,
  b.best_author AS author,
  mat.name AS material_type,
  COUNT(DISTINCT h.id) AS system_holds,
  COUNT(DISTINCT i.id) AS system_items,
--set the location code to filter on in the following two lines
  COUNT(DISTINCT h.id) FILTER(WHERE h.pickup_location_code ~ 'act') AS local_holds,
  COUNT(DISTINCT i.id) FILTER(WHERE i.location_code ~ 'act') AS local_items

FROM sierra_view.hold h
JOIN sierra_view.bib_record_item_record_link l
ON h.record_id = l.bib_record_id OR h.record_id = l.item_record_id
JOIN sierra_view.bib_record_property b
ON l.bib_record_id = b.bib_record_id
JOIN sierra_view.material_property_myuser mat
ON b.material_code = mat.code
JOIN sierra_view.item_record i
ON l.item_record_id = i.id

GROUP BY 1,2,3,b.best_title_norm
ORDER BY b.best_title_norm
```

#### Output    
| title | author| material_type | system_holds | system_items | local_holds | local_items |
| ----- | ----- | ------------- | ------------ | ------------ | ----------- | ----------- |
| The $100 startup : reinvent the way you make a living, do what you love, and create a new future | Guillebeau, Chris. | BOOK | 1 | 1 | 0 | 0 |
| $60,000,000,000 man |  | DVD OR VCD | 1 | 1 | 0 | 0 |
| 007 : for our eyes only |  | DVD OR VCD | 4 | 2 | 1 | 0 |
| The 1,000-year-old boy | Welford, Ross, author. | BOOK | 1 | 1 | 0 | 0 |
| 1,001 facts about dinosaurs | Clark, Neil D. L. | BOOK | 1 | 1 | 0 | 0 |
