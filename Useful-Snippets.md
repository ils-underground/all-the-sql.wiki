### Set Search Path
Locks in the schema (directory where all your tables are) so you don't have to type 'sierra_view.' before everything

```sql
set search_path='sierra_view';

-- Subsequent statements/scripts
```