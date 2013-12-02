## Initial Prep

* Using QGIS, Export shp to sqlite as stands.sqlite and rename to master.sqlite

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
sqlite3 atlanta.db(to go into atlanta database)
Attach allmsa.db. This can be done using the command ATTACH '/mnt/fastaccessDS/core/csv/allmsa.db' AS AM; note that we give the entire path of the database to be attached.
check the database list using sqlite> .databases you can see the output as

seq name file

0 main /mnt/fastaccessDS/core/csv/atlanta.db
2 AM /mnt/fastaccessDS/core/csv/allmsa.db

now you come to your actual target. Use the command 
INSERT INTO atlanta SELECT * FROM AM.atlanta;
```

## Run Scheduler

run it

copy optimal rxs to sqlite



