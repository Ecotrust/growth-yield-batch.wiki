## Initial Prep

* Using QGIS, Export shp to sqlite as stands.sqlite and rename to master.sqlite

## Attributes for BLM stands
Here's the list of fields we need for the stands:
```
Shapefile	Database	Notes
---------	--------	-----
PrjID		standid		unique across study area
MEAN_1		elev		meters, mean
 		slope		median/mean
 		aspect		majority based on classified slope map?
 		sitecls		numeric site class code  corresponds to a site tree/index combo
AcreAfter	acres	 
 		gnnfcid 	zonal majority
 		location	3 digit location or region code, based on our hand-drawn map
LAT		lat	 
n/a		habitat		LEAVE BLANK FOR NOW (plant association or habitat code)
n/a		batch 		LEAVE BLANK FOR NOW (a code to divide up the FVS runs)
n/a		rx		LEAVE BLANK FOR NOW (a comma-delimited list of valid rxs)
 		variant 	based on our hand drawn map
DIST_NAME	district	 
 		blmra		resource area
commname	mgmtgroup	BLM, NSOW, Exclusion/GrowOnly
```

* Copy fvs climate data to master database
    
```
python /e/git/growth-yield-batch/scripts/csv2sqlite.py FVSClimAttrs_NoClimateAdded.csv master.sqlite climate
```

* Using SQLITE Manager:
   
```
CREATE INDEX stand_idx ON climate(StandID);
```

* Copy FVS treelist to master database (derived from GNN treelive?)

```
python /e/git/growth-yield-batch/scripts/csv2sqlite.py Make_FVS_Treelist_Query.csv master.sqlite treelist
```

* Using SQLITE Manager:

```
CREATE INDEX gnn_fcid_idx ON treelist(GNN_FCID);
```

* Edit and run `prep_gyb.py`

## Run Growth&Yield Batch

within the batch project directory, create an `rx` directory and copy over from allrxs. Don't forget the `rx\includes` directory

build keys

batch fvs

copy fvsaggregate table to master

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


Create indexes
```
CREATE INDEX idx_fvsaggregate_var ON fvsaggregate (var);
CREATE INDEX idx_fvsaggregate_year ON fvsaggregate (year);
CREATE INDEX idx_fvsaggregate_cond ON fvsaggregate (cond);
CREATE INDEX idx_fvsaggregate_rx ON fvsaggregate (rx);
CREATE INDEX idx_fvsaggregate_climate ON fvsaggregate (climate);
CREATE INDEX idx_fvsaggregate_offset ON fvsaggregate ("offset");
CREATE INDEX idx_fvs ON fvsaggregate ("var", "rx", "cond", "site", "climate", "offset");
```

## Run Scheduler

*Important note: the scheduler only optimizes on a single climate scenario*

Copy `harvest-scheduler/example_scheduler_run.py` to your local dir and modify accordingly

Run it, "calibrate" it, rinse, repeat

copy optimal rxs to sqlite
```
python /e/git/growth-yield-batch/scripts/csv2sqlite.py __stands_rx.csv master.sqlite optimalrx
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
