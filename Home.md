## Project scope - priority list

1. [ ] Pull a model run (json) from Azure
2. [ ] [Create functions for combining model results sets](https://github.com/The-Strategy-Unit/nhp_reskit/issues/4)
3. [ ] [Read from new standalone params-only files](https://github.com/The-Strategy-Unit/nhp_outputs/issues/265)
4. [ ] [Retrieve scenario metadata given new params/results file scheme](https://github.com/The-Strategy-Unit/nhp_tagged_runs/issues/26)
5. [ ] Replace [nhp functionality in {su.azure}](https://github.com/The-Strategy-Unit/su.azure/blob/main/R/nhp.R)
6. [ ] Implement [`get_data` functionality from outputs app](https://github.com/The-Strategy-Unit/nhp_outputs/blob/main/R/fct_get_data.R) (canonical version of functionality)
7. [ ] Ensure processes in [`final_reports/azure.R`](https://github.com/The-Strategy-Unit/nhp_final_reports/blob/main/R/azure.R) are replicable
8. [ ] "We need to be able to obtain scenarios by ID, or by scheme/dataset/scheme code, or by metadata/tag, run stage, scenario_file"


## Project scope and antecedents: notes

Linked issues:
* https://github.com/The-Strategy-Unit/nhp_planning/issues/324
* https://github.com/The-Strategy-Unit/nhp_planning/issues/302
* https://github.com/The-Strategy-Unit/nhp_outputs/issues/183
* https://github.com/The-Strategy-Unit/nhp_outputs/issues/265
* https://github.com/The-Strategy-Unit/nhp_final_reports/issues/115
* https://github.com/The-Strategy-Unit/nhp_inputs_report_app/issues/110
* https://github.com/The-Strategy-Unit/nhp_tagged_runs/issues/26
* https://github.com/The-Strategy-Unit/nhp_schemes_report/issues/10
* https://github.com/The-Strategy-Unit/nhp_scenario_analysis/issues/9

> [1](https://github.com/The-Strategy-Unit/nhp_planning/issues/137#issuecomment-2546252363). We're moving from a single results file (json.gz) to standalone params-only (json) and results (parquet) files

> [2](https://github.com/The-Strategy-Unit/nhp_planning/issues/324#issuecomment-2955341739). Package should only be for results from v3.5 onwards

> [3](https://github.com/The-Strategy-Unit/nhp_inputs_report_app/issues/110#issue-2742951780). It may be possible for `nhp_inputs_report_app` to read params from json rather than a pin


Examples of processes that could be included:
* `get_container()` from Azure https://github.com/The-Strategy-Unit/su.azure/issues/6 https://github.com/The-Strategy-Unit/su.azure/blob/main/R/container.R
* `get_container()` https://github.com/The-Strategy-Unit/nhp_final_reports/blob/main/R/azure.R
* gist from Tom https://gist.github.com/tomjemmett/a61f964500b1a44964810815744535b4
* `get_container()` https://github.com/The-Strategy-Unit/nhp_outputs/blob/main/R/fct_get_data.R
* various steps in https://github.com/The-Strategy-Unit/nhp_final_reports/blob/main/R/insert-into-template.R
