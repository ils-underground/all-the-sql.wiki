### Orders Missing Locations
Finds order records across all accounting units with a location of none, likely indicating a misapplied grid during the record download

```sql
SELECT 
  rm.record_type_code||rm.record_num||'a' AS record_number,
  cmf.location_code AS location,
  o.accounting_unit_code_num AS accounting_unit,
  rm.creation_date_gmt::DATE AS created_date
FROM sierra_view.order_record o 
JOIN sierra_view.order_record_cmf cmf
ON o.id = cmf.order_record_id
JOIN sierra_view.record_metadata rm
ON o.id = rm.id
WHERE cmf.location_code = 'none'
```

#### Output
| record_number | location | accounting_unit | created_date|
| ------------- | -------- | --------------- | ------------|
﻿|o13118915a | none | 23 | 2022-01-06|
|o7420960a | none | 34 | 2021-03-11|
|o9143202a | none | 5 | 2021-04-26|
|o6535489a | none | 35 | 2021-12-01|
