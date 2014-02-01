
Post-GYB
==========

### fix failures

batch_fvs.py --failures-only

!!!!!!! Need to use plots dir to identify missing instead of relying on .err files


### Identify and remove stands with *any* failures
```
SELECT count(*), cond, rx, "offset" 
from trees_fvsaggregate group by cond, rx, "offset"

-- max of 252 (21 years x 13 climates) good!

Select * from (SELECT count(*) as cnt, cond, rx, "offset" from trees_fvsaggregate group by cond, rx, "offset" ) where cnt < 252

-- now identify all cond that show up in that list

Select cond
from (SELECT count(*) as cnt, cond, rx, "offset" from trees_fvsaggregate group by cond, rx, "offset" ) 
where cnt < 252
group by cond

DELETE FROM trees_fvsaggregate
WHERE cond in (25619, 50225, 55988);
-- May be more elegant way? 
```

### Schedule

TODO 

### Explore
Graph of carbon over time for grow only, one line per climate scenario

