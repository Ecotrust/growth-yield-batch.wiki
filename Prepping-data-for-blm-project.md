## Initial Prep

* Using QGIS, Export shp to sqlite as stands_orig.sqlite
* Copy to master.sqlite
```
cp stands_orig.sqlite master.sqlite
```

* Attributes for BLM stands
Here's the list of fields we need for the stands:
```
Shapefile	Database	Notes
---------	--------	-----
PrjID       standid     unique across study area
AvgElevM    elev        meters, mean
b_slope     slope       median/mean
b_aspect    aspect      majority based on classified slope map?
SiteClass   sitecls     numeric site class code  corresponds to a site tree/index combo
acres       acres    
GNN_FCID    gnnfcid     zonal majority
LocCode     location    3 digit location or region code, based on our hand-drawn map
LAT         lat  
--          habitat     LEAVE BLANK FOR NOW (plant association or habitat code)
--          batch       LEAVE BLANK FOR NOW (a code to divide up the FVS runs)
--          rx      LEAVE BLANK FOR NOW (a comma-delimited list of valid rxs)
Variant     variant     based on our hand drawn map
DIST_NAME   district     
--          blmra       resource area
Category    mgmtgrp         BLM, NSOW, GO (Exclusion/GrowOnly)
```

* Fix location codes; use only National Forest code. See `scripts/blm/fix_location.sql`

* Change field names on stands table to match; see `~/src/growth-yield-batch/scripts/blm/blm_stands_structure.sql`

* Fill in `rx` based on mgmt group and variant (e.g. Exclusion gets a '1', NSOW gets a '1,3,4', everything else = blank) .. use `~/src/growth-yield-batch/scripts/blm/blm_apply_rxs_to_stands.py`

* fill in `batch` (all or some sort of stratified random sampling) ... use `~/src/growth-yield-batch/scripts/blm/blm_stratified_sampling_batch.py`

* Import treelists and climate

Treelists can be found at `/g/projects/projects2013/BLMForestTool/Data/Processed/Treelists` and Climate inputs at `/g/projects/projects2013/BLMForestTool/Data/Source/climate/Climate-FVS/GNN_Climate-FVS_Input_Data`

```
python ~/src/growth-yield-batch/scripts/csv2sqlite.py treelists/FVS_GNN_Treelist.csv master.sqlite treelist
python ~/src/growth-yield-batch/scripts/csv2sqlite.py treelists/FVS_GNN_Snaglist.csv master.sqlite treelist
python ~/src/growth-yield-batch/scripts/csv2sqlite.py climate/FVSClimAttrs.csv master.sqlite climate
```

* Modify DEmtwm from climate data
```
UPDATE climate
SET DEmtwm = 0.000001
WHERE DEmtwm = 0
-- maybe do other DE*
```

* Create indexes
```
sqlite3 master.sqlite "CREATE INDEX stand_idx ON climate(StandID);"
sqlite3 master.sqlite "CREATE INDEX scenario_idx ON climate(Scenario);"
sqlite3 master.sqlite "CREATE INDEX gnn_fcid_idx ON treelist(GNN_FCID);"
sqlite3 master.sqlite "CREATE INDEX standid_idx ON stands(standid);"
```

* Edit and run `blm/prep_gyb.py <batch>` .. where batch is `sample` or `all`

```
unbuffer python ~/src/growth-yield-batch/scripts/blm/prep_gyb.py all | tee all.log
```

## Run Growth&Yield Batch

within the batch project directory, create an `rx` directory and copy over from allrxs. Don't forget the `rx\includes` directory

* build keys
* batch fvs

## Post-processing

* fix failures

`batch_fvs.py --fix --cores=X`

Keep going and debugging until you can ensure that the remaining plots simply are not valid.

* copy fvsaggregate table to master

```
sqlite3 master.sqlite
ATTACH 'PN1A/final/data.db' AS D; 
-- confirm
.databases

-- Create the table
CREATE TABLE fvsaggregate AS SELECT * FROM D.trees_fvsaggregate;

-- If you want to merge the data to an existing table, there is also an INSERT
INSERT INTO fvsaggregate SELECT * FROM D.trees_fvsaggregate;
```

* Identify and remove stands with *any* failures
```
create index ix_condrxoff ON fvsaggregate (cond, rx, "offset");

-- should give max of 273 (21 time periods x 13 climates) good!
SELECT max(n) 
FROM (SELECT count(*) as n, cond, rx, "offset" 
      FROM fvsaggregate
      GROUP by cond, rx, "offset") t;

-- identify all cond that do not have complete records
SELECT cond
FROM (SELECT count(*) as cnt, cond, rx, "offset"
      FROM fvsaggregate
      GROUP BY cond, rx, "offset" )
WHERE cnt < 273
GROUP BY cond;

-- May be more elegant way to delete them??
DELETE FROM fvsaggregate
WHERE cond in ("4411", "5506", "5785", "30040", "48743", "48844", "48849", "49974", "52621", "52721", "52965", "53299", "53370", "57282");

-- dont need this anymore
DROP index ix_condrxoff;
```

* Create other indexes
```
CREATE INDEX idx_fvsaggregate_var ON fvsaggregate (var);
CREATE INDEX idx_fvsaggregate_year ON fvsaggregate (year);
CREATE INDEX idx_fvsaggregate_cond ON fvsaggregate (cond);
CREATE INDEX idx_fvsaggregate_rx ON fvsaggregate (rx);
CREATE INDEX idx_fvsaggregate_climate ON fvsaggregate (climate);
CREATE INDEX idx_fvsaggregate_offset ON fvsaggregate ("offset");
CREATE INDEX idx_fvs ON fvsaggregate ("var", "rx", "cond", "site", "climate", "offset");
CREATE INDEX idx_yearclim ON fvsaggregate ("year", "climate");
```

#### Run summary queries

TODO

    how many stand ids have gnn pixels without treelists
    how many stands actually have fvsaggregate results
    counts of stands, gnnfcids, years, cliimate, variant, rx, offset... summary
    area broken down by mgmtgroup, district
    output shapefile

## Run Scheduler

#### preprocess using sql query

```
drop table fvs_stands;

create table fvs_stands as 
	select  
		total_stand_carbon * acres as carbon,
		removed_merch_bdft * acres / 1000.0 as timber,
		NSONEST * acres as owl,
		removed_merch_bdft * slope * acres / 1000.0 as cost, -- OK as proxy
	    year,
	    standid,
        fvs.rx as rx,
        "offset",
	    climate,
	    acres
	from fvsaggregate fvs
	join stands as s
	on s.standid = fvs.cond
	WHERE fvs.total_stand_carbon is not null -- should remove any blanks
	ORDER BY standid, year; 

-- add indexes for year and climate
create index ix_fvs_stands_rxoff ON fvs_stands (rx, "offset");
create index ix_fvs_stands_all ON fvs_stands (standid, rx, "offset", climate);
```

*Important note: the scheduler only optimizes on a single climate scenario*

* Copy `harvest-scheduler/example_scheduler_run.py` to your local dir and modify accordingly

Run it, "calibrate" it, rinse, repeat

copy optimal rxs to sqlite
```
python /e/git/growth-yield-batch/scripts/csv2sqlite.py __stands_rx.csv master.sqlite optimalrx
```
OR
```
for i in *_stands_rx.csv; do echo $i; csv2sqlite $i ../master.sqlite optimalrx; done
```


## Query it

Query sqlite db (this is slow, need to optimize indexes)
```
 CREATE TABLE try1 AS
        SELECT fvs.year as year, fvs.climate as climate,
                sum(calc_carbon) as carbon, sum(after_total_ft3) as volume,
                sum(removed_merch_bdft) as timber, avg(FIREHZD) as fire,
                avg(NSONEST) as owl
                -- todo sum(NSONEST + acres)
        FROM fvsaggregate AS fvs
        JOIN optimalrx AS opt
        ON fvs.cond = opt.stand
        -- todo join with stands to get acres
        WHERE calc_carbon IS NOT NULL
        AND opt.rx = fvs.rx
        AND opt.offset = fvs.offset
        GROUP BY fvs.year, fvs.climate
```

Output to csv and graph in R
```
d <- read.csv("output.csv")
ggplot(data=d, aes(x=year, y=carbon, group=climate, color=climate)) + geom_line()
```
