The germinator project now includes scripts that generate json-format statistics for phylesystem instances and for synthetic trees.

### Fields for phylesystem reports

* unique_OTU_count
* OTU_count
* reported_study_count
* study_count
* nominated_study_count
* nominated_study_OTU_count
* nominated_study_unique_OTU_count
* run_time - ISO elapsed time for processing, including queries


### Fields for synthesis reports

* study_count - integer length of list of studies returned
* reported_study_count - integer number of studies that returned otus when queried
* total_OTU_count - integer length of list of all OTUs retrieved by study queries
* unique_OTU_count - integer length of list without duplicates
* run_time - ISO elapsed time for processing, including queries

