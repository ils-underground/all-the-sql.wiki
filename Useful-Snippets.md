### Check Digits
Output record numbers including their check digits

```sql
SELECT
  rm.record_type_code||rm.record_num||
  COALESCE(
    CAST(
        NULLIF(
        (
            ( rm.record_num % 10 ) * 2 +
            ( rm.record_num / 10 % 10 ) * 3 +
            ( rm.record_num / 100 % 10 ) * 4 +
            ( rm.record_num / 1000 % 10 ) * 5 +
            ( rm.record_num / 10000 % 10 ) * 6 +
            ( rm.record_num / 100000 % 10 ) * 7 +
            ( rm.record_num / 1000000 ) * 8
         ) % 11,
         10
         )
  AS CHAR(1)
  ),
  'x'
 ) AS record_number
FROM sierra_view.record_metadata rm
```

### Create CTE (Common Table Expression)
Build an on the fly table for use elsewhere in your query

```sql
--- creates my_cte table containing just the ids of rows in the record_metadata table representing bib records
WITH my_cte AS
(
SELECT
  id
FROM sierra_view.record_metadata
WHERE record_type_code = 'b'
)

---Now you can use that table as you would any ordinary one like so
SELECT
  b.best_title
FROM sierra_view.bib_record_property b
JOIN my_cte cte
ON b.bib_record_id = cte.id
```


### Set Search Path
Locks in the schema (directory where all your tables are) so you don't have to type 'sierra_view.' before everything

```sql
SET search_path = 'sierra_view';

-- Subsequent statements/scripts
```