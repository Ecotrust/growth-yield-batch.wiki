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