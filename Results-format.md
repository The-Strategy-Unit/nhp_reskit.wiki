## Azure results storage

Azure Storage >
  MLCSU-StrategyUnit-Prod >
    Storage Accounts >
      nhpsa (ADLS Gen2) >
        Blob Containers >
          results >
            aggregated-model-results


Scheme code > Model run date > Model run datetime > parquet files (all with same 10 cols):

* acuity.parquet
  * 10 cols: pod, sitetret, measure, acuity, model_run, value, dataset, scenario, app_version, create_datetime
* age (same cols)
* attendance
* avoided_activity
* default
* sex+age_group
* sex+tretspef
* step_counts
* tretspef_raw
* tretspef_raw+los_group

and params.json
