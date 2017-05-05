## Examples
### Most X of the Day
```sql
SELECT X, count(X)
FROM some_table
WHERE some_condition AND date_column BETWEEN '2016-04-01 00:00:00' AND '2016-04-01 23:59:00'
GROUP BY X
ORDER BY COUNT(X) DESC
```
### Top X of the day (Historical)
```sql
SELECT date, X, MAX(count)
FROM (SELECT DATE(date_column) as date, X, COUNT(X) as count
      FROM some_table
      WHERE some_condition
      GROUP BY DATE(date_column), symbol
      ORDER BY DATE(date_column) DESC, COUNT(X) DESC
) AS whatever
GROUP BY date
ORDER BY date DESC, count DESC
```
### Find containing
```sql
SELECT * FROM some_table WHERE some_column LIKE "%string to look for%"
```
### Rows per date
```sql
SELECT DISTINCT(DATE(date_column)), count(date_column)
FROM some_table GROUP BY DATE(date_column)
```