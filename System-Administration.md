### User Permissions
Retrieves permissions assigned to each user

```sql
SELECT
  u.name
  ,u.full_name
  ,u.statistic_group_code_num
  ,p.permission_num
  ,p.permission_name
FROM sierra_view.iii_user_permission_myuser p
JOIN sierra_view.iii_user u
ON p.user_name = u.name
ORDER BY u.name, p.permission_num
```

#### Output
| name | full_name | statistic_grou_code_num | permission_num | permission_name |
| ---- | --------- | ----------------------- | -------------- | --------------- |
| xample1 | Example User 1 | 131 | 1059 | View Outstanding Holds |
| xample2 | Example User 2 | 137 | 58 | Notice History |
| xample2 | Example User 2 | 137 | 198 | Access to web-based documentation |

