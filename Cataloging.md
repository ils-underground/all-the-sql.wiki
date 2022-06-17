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

### Find unused codes

Finds codes that are not present in any records.  In this example we are finding unused item types.

```sql
SELECT
  it.code AS itype_code,
  it.name AS itype_name
  
FROM sierra_view.itype_property_myuser it
LEFT JOIN sierra_view.item_record i
ON i.itype_code_num = it.code 
--Optional location limit
--AND i.location_code ~ '^ntn'

WHERE it.name != '' 
GROUP BY 1,2
HAVING SUM(CASE
  WHEN i.itype_code_num IS NULL THEN 0
  ELSE 1
  END) = 0

ORDER BY it.code
```

#### Output
| itype_code | itype_name |
| ---------- | ---------- |
| 39 | Word Cass HD ﻿|
| 115 ﻿| YA VHS F |
| 122﻿| YA CD-ROM Circ |

### Items Attached to Multiple Bibs

Identifies items records that have been linked to multiple bib records

```sql
SELECT
  ir.record_type_code||ir.record_num||'a' AS item_number,
  i.location_code,
  r.record_type_code||r.record_num||'a' AS bib_number,
  b.best_title AS title

FROM sierra_view.record_metadata AS r
JOIN sierra_view.bib_record_item_record_link AS l
ON l.bib_record_id = r.id
JOIN sierra_view.record_metadata AS ir
ON ir.id = l.item_record_id
JOIN sierra_view.item_record AS i
ON l.item_record_id = i.id
JOIN sierra_view.bib_record_property AS b
ON l.bib_record_id = b.bib_record_id

WHERE l.item_record_id IN (
  SELECT
    l.item_record_id

  FROM sierra_view.bib_record_item_record_link AS l

  GROUP BY l.item_record_id
  HAVING COUNT(item_record_id) > 1
)

ORDER BY 1,4
```

#### Output
| item_number| location_code | bib_number | title |
| ---------- | ------------- | ---------- | ----- |
| i4793892a | ntnr ﻿| b1738143a ﻿| Atlas of the city of Newton, Massachusetts |
| i4793892a ﻿| ntnr ﻿| b1775182a ﻿| Insurance maps of Newton, Massachusetts |
| i4793892a ﻿| ntnr ﻿| b1751708a ﻿| Newton atlases, 1871-1946 |
| i6754949a ﻿| norae ﻿| b2311991a ﻿| High impact coursebook |
| i6754949a ﻿| norae ﻿| b2311994a ﻿| High impact teacher's manual |
| i6754949a ﻿| norae ﻿| b2111553a ﻿| High impact workout |

