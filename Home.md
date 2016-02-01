# Open Tree of Life: Start here

The Open Tree of Life project centers around a corpus of phylogenetic trees, all aligned to a common reference taxonomy (OTT).

The web application for adding trees to the corpus is accessed [here](https://tree.opentreeoflife.org/curator).

The software is divided into subsystems, each of which has its own github repository.  The germinator repository (and its wiki) holds code, tests, and documentation that relate subsystems to one another, or otherwise don't belong to any particular subsystem.

The overall software functions are: 

* corpus management ([peyotl](../../peyotl) repo), access ([phylesystem-api](../../phylesystem-api) repo), and indexing ([oti](../../oti) repo) (see [article](http://dx.doi.org/10.1093/bioinformatics/btv276))
* user-facing web application for tree curation ([opentree](../../opentree) repo)
* supertree methods ([treemachine](../../treemachine) repo, [propinquity](https://github.com/mtholder/propinquity) repo) for making an overall "tree of life" (see [article](http://dx.doi.org/10.1073/pnas.1423041112) and [tree browser web application](https://tree.opentreeoflife.org/))
* reference taxonomy construction ([reference-taxonomy](../../reference-taxonomy) repo) and name resolver ([taxomachine](../../taxomachine) repo)

For a list of the repositories with a brief description of each, see [here](http://opentreeoflife.github.io/).

Some of the system-wide documentation of the kind that properly belongs in the germinator repository is currently housed in the [opentree repository wiki](https://github.com/OpenTreeOfLife/opentree/wiki), for historical reasons. Many of these documents cover topics far beyond the web app. It is intended that these documents will move to the germinator repository eventually.

The '[deployment system](https://github.com/OpenTreeOfLife/opentree/tree/master/deploy)' is also in the opentree repository and needs to be moved here.

## Web API user documentation

[V2 API documentation](https://github.com/OpenTreeOfLife/opentree/wiki/Open-Tree-of-Life-APIs) - also obsolete [v1](https://github.com/OpenTreeOfLife/opentree/wiki/Open-Tree-of-Life-APIs-V1) and under-construction [v3](https://github.com/OpenTreeOfLife/opentree/wiki/Open-Tree-of-Life-APIs-v3)

[Tutorials](https://github.com/OpenTreeOfLife/opentree/wiki/Tutorials)

## Libraries

[Libraries for working with opentree in various languages (service bindings and wrappers, etc.)]
(https://github.com/OpenTreeOfLife/opentree/wiki/Libraries-for-working-with-opentree-in-various-languages-(service-bindings-and-wrappers,-etc.))

## Nexson

Each tree belongs to a published studies, so trees belonging to a study are collected together into a 'Nexson file' for the study.  The Nexson format is central to the architecture. It's derived from [NeXML](http://nexml.org/) and is documented [here](https://www.google.com/url?q=https://github.com/OpenTreeOfLife/phylesystem-api/wiki/NexSON&sa=D&ust=1454095658918000&usg=AFQjCNGSkO6252buCGIwZk-QwdkDBXrW0w).

## Reference taxonomy

[Reference taxonomy (OTT)](https://github.com/OpenTreeOfLife/reference-taxonomy/wiki)

[Downloads](http://files.opentreeoflife.org/ott/)

## Internal documentation

[API testing](https://github.com/OpenTreeOfLife/germinator/blob/master/TESTING.md)

[Caching results from common API calls](https://github.com/OpenTreeOfLife/opentree/wiki/Caching-results-from-common-API-calls)

[Document store requirements gathering](https://github.com/OpenTreeOfLife/opentree/wiki/Document-store-requirements-gathering)

[Phylogenetic graph for the finding a supertree based on ranks](https://github.com/OpenTreeOfLife/opentree/wiki/phylogenetic-graphs)