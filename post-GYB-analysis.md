### fix failures

`batch_fvs.py --fix --cores=X`

Keep going and debugging until you can ensure that the remaining plots simply are not valid.

### Identify and remove stands with *any* failures
```
create index ix_condrxoff ON trees_fvsaggregate (cond, rx, "offset");

-- should give max of 273 (21 time periods x 13 climates) good!
SELECT max(n) 
FROM (SELECT count(*) as n, cond, rx, "offset" 
      FROM trees_fvsaggregate
      GROUP by cond, rx, "offset") t;

-- identify all cond that do not have complete records
SELECT cond
FROM (SELECT count(*) as cnt, cond, rx, "offset"
      FROM trees_fvsaggregate
      GROUP BY cond, rx, "offset" )
WHERE cnt < 273
GROUP BY cond;

-- May be more elegant way to delete them??
DELETE FROM trees_fvsaggregate
WHERE cond in (25619, 50225, 55988);
```

### Schedule

TODO 

### Explore
Graph of carbon over time for grow only, one line per climate scenario

