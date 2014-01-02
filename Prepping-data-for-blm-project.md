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
commname	mgmtgrp	        BLM, NSOW, GO (Exclusion/GrowOnly)
```

 Change field names on stands table to match

```
CREATE TABLE "stands" (
  OGC_FID INTEGER PRIMARY KEY,
  GEOMETRY BLOB , 
  area FLOAT, 
  perimeter FLOAT, 
  inside INTEGER, 
  slope FLOAT, 
  aspect FLOAT, 
  elev FLOAT, 
  gnnfcid INTEGER, 
  sitecls INTEGER, 
  acres FLOAT, 
  standid INTEGER, 
  location INTEGER, 
  lat FLOAT, 
  variant VARCHAR(3), 
  rx VARCHAR(128), 
  batch VARCHAR(10),
  mgmtgrp TEXT)

-- modify to map the stands_orig structure to this
-- e.g.   PrjID as standid, 

INSERT INTO stands (OGC_FID, GEOMETRY, area, perimeter, inside, slope, 
                    aspect, elev, gnnfcid, sitecls, acres, standid, 
                    location, lat, variant, rx, batch, mgmtgrp)
SELECT 
	OGC_FID as OGC_FID,
	GEOMETRY as GEOMETRY,
    area as area, 
    perimeter as permimeter, 
    inside as inside,
    slope as slope,
    aspect as aspect,
    elev as elev,
    gnnfcid as gnnfcid,
    sitecls as sitecls,
    acres as acres,
    standid as standid,
    location as location,
    lat as lat,
    variant as variant,
    rx as rx,
    batch as batch,
    mgmtgrp as mgmtgrp
FROM stands_orig
```

* Fill in `rx` based on mgmt group and variant (e.g. Exclusion gets a '1', NSOW gets a '1,3,4', everything else = blank) .. use `~/src/growth-yield-batch/scripts/preproc/blm_apply_rxs_to_stands.py`

* fill in `batch` (all or some sort of stratified random sampling) ... use `~/src/growth-yield-batch/scripts/preproc/blm_stratified_sampling_batch.py`

* Import treelists and climate

Treelists can be found at `/g/projects/projects2013/BLMForestTool/Data/Processed/Treelists` and Climate inputs at `/g/projects/projects2013/BLMForestTool/Data/Source/climate/Climate-FVS/GNN_Climate-FVS_Input_Data`

```
python ~/src/growth-yield-batch/scripts/csv2sqlite.py treelists/FVS_GNN_Treelist.csv master.sqlite treelist
python ~/src/growth-yield-batch/scripts/csv2sqlite.py treelists/FVS_GNN_Snaglist.csv master.sqlite treelist
python ~/src/growth-yield-batch/scripts/csv2sqlite.py climate/FVSClimAttrs.csv master.sqlite climate
```

* Create indexes
```
sqlite3 master.sqlite "CREATE INDEX stand_idx ON climate(StandID);"
sqlite3 master.sqlite "CREATE INDEX scenario_idx ON climate(Scenario);"
sqlite3 master.sqlite "CREATE INDEX gnn_fcid_idx ON treelist(GNN_FCID);"
sqlite3 master.sqlite "CREATE INDEX standid_idx ON stands(standid);"
```

* Edit and run `prep_gyb.py <batch>` .. where batch is `sample` or `all`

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
