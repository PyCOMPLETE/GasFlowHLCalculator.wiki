# Download and recalculate data:

- Go to the tool folder
```
cd /afs/cern.ch/work/e/ecldcode/heat_load_workspace/tools/GasFlowHLCalculator
```

- Download fill timestamps for desired period (multiple periods can be specified in the list)
```
python h000_get_fill_info.py
```

- Download raw data for all fills in the period
```
 python 000_get_data_for_hl_recalc.py
```



