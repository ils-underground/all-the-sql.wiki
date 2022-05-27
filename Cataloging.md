### Duplicate ISBN's

Finds records that share i indexed fields

```sql
SELECT
  rm.record_type_code||rm.record_num||'a' AS bnumber,
  p.index_entry
FROM sierra_view.phrase_entry AS p
JOIN sierra_view.bib_record AS b
ON p.record_id = b.record_id AND p.index_tag = 'i'
JOIN sierra_view.record_metadata rm
ON b.id = rm.id

--presently limited to e-books
WHERE b.bcode2='h'AND
p.index_entry IN 
(
  SELECT
    p.index_entry
  FROM sierra_view.phrase_entry as p
  WHERE p.index_tag = 'i'
  GROUP BY p.index_entry
  HAVING count(p.id) > 1
)
ORDER BY
p.index_entry, rm.record_num
```

#### Output
| bnumber | index_entry|
| ------- | -----------|
| b3967805a | 0000000949electronicbk|
| b3980442a | 0000000949electronicbk|
| b4010186a | 0000000949electronicbk|
| b4025298a | 0000000949electronicbk|
