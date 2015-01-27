# Overview


The germinator project now includes scripts that generate json-format statistics for phylesystem instances and for synthetic trees.

## Report generation scripts
Both scripts pull data via api calls, accumulate counts of studies and otus within the studies and generates a json record.  The record is added to a json structure of records from previous runs, keyed by the time (at end of the analysis).  Time is recorded as ISO 8601 with hour resolution (i.e., formatted '%Y-%m-%dT%HZ').

### phylesystem_stats.py  
### synthesis_stats.py


## Report 'push' scripts
These scripts use rrsync to push the output of the generation scripts to the
appropriate location in a web2py application running on a server machine.  Use of rrsync requires a web2py
installation and appropriate ssh public-key configuration.  The current configuration pushes to a folder called 'statistics', within a web2py installation (e.g., HOST:/home/USER/web2py/applications/opentree/static/).  The push script specifies the statistics folder, and the location on the web2py server is specified in the server's .ssh/authorized_keys file

##Report Formats


### Fields for phylesystem reports

* reported\_study\_count - integer length of list of studies returned
* study_count - integer number of studies that returned otus when queried 
* OTU\_count - integer count of OTUs in studies
* unique\_OTU\_count - count of OTUs without duplicates
* nominated\_study\_count - count of 'nominated' studies (= not marked ot:notIntendedForSynthesis)
* nominated\_study\_OTU\_count - count of OTUs in nominated studies
* nominated\_study\_unique\_OTU_count - count of OTUs in nominated studies w/o duplicates
* run_time - elapsed time for processing, including queries


### Fields for synthesis reports

* reported\_study\_count - integer length of list of studies in synthesis returned 
* study_count - integer number of studies that returned otus when queried (subset of previous)
* total\_OTU\_count - integer length of list of all OTUs retrieved by study queries
* unique\_OTU\_count - integer length of list without duplicates
* run_time - elapsed time for processing, including queries

