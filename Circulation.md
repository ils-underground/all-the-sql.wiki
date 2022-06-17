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
