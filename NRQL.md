## Count of a custom metric over time
```sql
SELECT COUNT(newrelic.timeslice.value)
FROM Metric
WHERE metricTimesliceName LIKE '/Foo/Bar/some_metric'
SINCE 42 DAYS AGO
TIMESERIES
```