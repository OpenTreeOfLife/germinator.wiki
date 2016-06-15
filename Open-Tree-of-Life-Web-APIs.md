This is the documentation of v3.0 of the Open Tree of Life APIs, released April 7, 2016. We plan to deprecate [version 2.0 APIs](https://github.com/OpenTreeOfLife/opentree/wiki/Open-Tree-of-Life-APIs) in June 2016. If you have trouble with either version of the APIs, please leave a [feedback issue](https://github.com/OpenTreeOfLife/feedback/issues) or contact us using one of the other methods on our [contact page](https://tree.opentreeoflife.org/contact).

* [[Release notes for web API v3]] for users of v2

The base URL for all services:

	https://api.opentreeoflife.org/v3/

Links to methods for the various OpenTree components:

* [synthetic tree](#synthetic-tree-methods)
* [taxonomy](#taxonomy-methods)
* [taxonomic name resolution (TNRS)](#tnrs-methods)
* [studies (phylesystem)](#study-methods)

There are detailed descriptions of the [[Open Tree API datatypes]] (standardized sets of fields returned by some methods). Note that new fields may be added (and documented) in the future without versioning this API.

## Synthetic tree methods

Methods for accessing the synthetic tree of life. For details, see the [[Synthetic tree API v3]] page, or click on any method name.

| URL                                        | Summary                |
| -------------------------------------------|------------------------|
|[`/tree_of_life/about`](https://github.com/OpenTreeOfLife/germinator/wiki/Synthetic-tree-API-v3#about_tree) | Return information about the current synthetic tree. |
|[`/tree_of_life/node_info`](https://github.com/OpenTreeOfLife/germinator/wiki/Synthetic-tree-API-v3##node_info) | Return information about a node in the tree. |
|[`/tree_of_life/mrca`](https://github.com/OpenTreeOfLife/germinator/wiki/Synthetic-tree-API-v3##mrca) | Return the most recent common ancestor of a set of nodes in the synthetic tree. |
|[`/tree_of_life/subtree`](https://github.com/OpenTreeOfLife/germinator/wiki/Synthetic-tree-API-v3##subtree_tree) | Return the complete subtree below a given node. |
|[`/tree_of_life/induced_subtree`](https://github.com/OpenTreeOfLife/germinator/wiki/Synthetic-tree-API-v3##induced_subtree) | Return the induced subtree on the synthetic tree that relates a set of nodes. |

## Taxonomy methods

Methods for accessing information about the Open Tree Taxonomy (OTT). For details, see the [[Taxonomy API v3]] page, or click on any method name.

| URL                                        | Summary                |
| -------------------------------------------|------------------------|
|[`/taxonomy/about`](https://github.com/OpenTreeOfLife/germinator/wiki/Taxonomy-API-v3#about_taxonomy) | Return information about the taxonomy, including version. |
|[`/taxonomy/mrca`](https://github.com/OpenTreeOfLife/germinator/wiki/Taxonomy-API-v3#mrca) | Return the taxon that is the  most recent common ancestor (MRCA) of a set of taxa. |
|[`/taxonomy/subtree`](https://github.com/OpenTreeOfLife/germinator/wiki/Taxonomy-API-v3#subtree_taxonomy) | Return the taxonomy subtree descended from specified taxon. |
|[`/taxonomy/taxon_info`](https://github.com/OpenTreeOfLife/germinator/wiki/Taxonomy-API-v3#taxon) | Return information about a specified taxon. |

## TNRS methods

Methods for taxonomic name reconciliation (TNRS) based on the Open Tree Taxonomy. For details, see the [[TNRS API v3]] page, or click on any method name.

| URL                                        | Summary                |
| -------------------------------------------|------------------------|
|[`/tnrs/match_names`](https://github.com/OpenTreeOfLife/germinator/wiki/TNRS-API-v3#match_names) | Return a list of potential matches to known taxonomic names. |
|[`/tnrs/autocomplete_name`](https://github.com/OpenTreeOfLife/germinator/wiki/TNRS-API-v3#autocomplete_name) | Return a list of potential matches, given a partial taxonomic name. |
|[`/tnrs/contexts`](https://github.com/OpenTreeOfLife/germinator/wiki/TNRS-API-v3#contexts) | Return a list of pre-defined taxonomic contexts (i.e. clades), which can be used to limit the scope of tnrs queries. |
|[`/tnrs/infer_context`](https://github.com/OpenTreeOfLife/germinator/wiki/TNRS-API-v3#infer_context) | Return a taxonomic context given a list of taxonomic names. |


## Study methods

Methods for accessing published phylogenies in the phylesystem datastore. For details, see the [[Studies API v3]] page, or click on any method name.

| URL                                        | Summary                |
| -------------------------------------------|------------------------|
|[`/studies/find_studies`](https://github.com/OpenTreeOfLife/germinator/wiki/Studies-API-v3#find_studies) | Return studies that match a given property. |
|[`/studies/find_trees`](https://github.com/OpenTreeOfLife/germinator/wiki/Studies-API-v3#find_trees) | Return trees (and containing studies) that match a given property. |
|[`/studies/properties`](https://github.com/OpenTreeOfLife/germinator/wiki/Studies-API-v3#properties) | Return the list of properties that can be used to search studies and trees. |
|[`/study/{STUDY_ID}`](https://github.com/OpenTreeOfLife/germinator/wiki/Studies-API-v3#study) | Return a study. |
|[`/study/{STUDY_ID}/tree/{TREE_ID}`](https://github.com/OpenTreeOfLife/germinator/wiki/Studies-API-v3#tree) | Return a tree from within a study. |
