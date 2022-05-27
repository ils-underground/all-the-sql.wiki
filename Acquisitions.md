### Fund Report
Reproduces report found within Sierra's Funds function

```sql
SELECT
  DISTINCT f.fund_code AS "Fund Code"
  ,fn.name AS "Fund Name"
  ,ROUND(CAST(f.appropriation AS NUMERIC (12,2))/100,2)::MONEY AS Appropriation
  ,ROUND(CAST(f.expenditure AS NUMERIC (12,2))/100,2)::MONEY AS Expenditure
  ,ROUND(CAST(f.encumbrance AS NUMERIC (12,2))/100,2)::MONEY AS Encumbrance
  ,ROUND(CAST((f.appropriation - f.expenditure- f.encumbrance) AS NUMERIC (12,2))/100,2)::MONEY AS "Free Balance"
  ,ROUND(CAST((f.appropriation - f.expenditure) AS NUMERIC (12,2))/100,2)::MONEY AS "Cash Balance"
FROM sierra_view.fund f
JOIN sierra_view.accounting_unit a
ON f.acct_unit = a.code_num
JOIN sierra_view.fund_master fm
ON f.fund_code = fm.code AND fm.accounting_unit_id = a.id
JOIN sierra_view.fund_property fp
ON fm.id = fp.fund_master_id AND fp.fund_type_id = '1'
JOIN sierra_view.fund_property_name fn
ON fp.id = fn.fund_property_id

WHERE
f.fund_type = 'fbal'
ORDER BY 1
```

#### Output
| Fund Code | Fund Name | Appropriation | Expenditure | Encumbrance | Free Balance | Cash Balance |
| --------- | --------- | ------------- | ----------- | ----------- | ------------ | ------------ |
| 000 | 000s | $1,000.00 | $823.24 | $106.99 | $69.77 | $176.76 |
| 100 | 100s | $4,000.00 | $3,730.46 | $295.77 | -$26.23 | $269.54 |
| 200 | 200s | $2,000.00 | $1,857.87 | $77.80 | $64.33 | $142.13 |
| 300 | 300-349 | $8,000.00 | $7,517.99 | $15.95 | $466.06 | $482.01 |
| 350 | 350-399 | $0.00 | $0.00 | -$26.96 | $26.96 | $0.00 |
| 400 | 400s | $1,000.00 | $807.96 | $19.99 | $172.05 | $192.04 |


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
| record_number | location | accounting_unit | created_date |
| ------------- | -------- | --------------- | ------------ |
|o7420960a | none | 34 | 2021-03-11|
|o9143202a | none | 5 | 2021-04-26|
|o6535489a | none | 35 | 2021-12-01|
