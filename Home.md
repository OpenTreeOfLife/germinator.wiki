# Open Tree of Life: Start here

The Open Tree of Life project centers around a corpus of phylogenetic trees, called the 'phylesystem'.  All trees are aligned to a common reference taxonomy (OTT).  One application of the phylesystem is to provide the inputs for creating a 'supertree' covering all life.

Some general information about the project, with a list of personnel, is [here](https://tree.opentreeoflife.org/about/open-tree-of-life).

## The web applications

### Corpus browser and study curation tool

Start the phylesystem browser and curation tool [here](https://tree.opentreeoflife.org/curator).
If you are submitting trees, you are encouraged to read [the tree submission documentation](https://github.com/OpenTreeOfLife/opentree/wiki/Submitting-phylogenies-to-Open-Tree-of-Life) first.

### Supertree browser

Start the supertree browser web application [here](https://tree.opentreeoflife.org/).  For a description of how the supertree was made, see the article ["Synthesis of phylogeny and taxonomy into a comprehensive tree of life"](http://dx.doi.org/10.1073/pnas.1423041112).

### Reference taxonomy browser

Browse the reference taxonomy [here](https://tree.opentreeoflife.org/taxonomy/browse?id=93302).  For description of the taxonomy see [here](https://github.com/OpenTreeOfLife/reference-taxonomy/blob/master/doc/README.md).

## Documentation for programmers using the phylesystem and Open Tree services

There is a web API that enables access to the corpus, and provides other services.

* [V2 API documentation](https://github.com/OpenTreeOfLife/opentree/wiki/Open-Tree-of-Life-APIs)
* [Tutorials](https://github.com/OpenTreeOfLife/opentree/wiki/Tutorials) - how to do things with the APIs

There are also some libraries for working with opentree in various languages (service bindings and wrappers, etc.)

* [The peyotl phylesystem management library](http://opentreeoflife.github.io/peyotl/) - you can use it with your own local clone of phylesystem

* [rotl](https://github.com/ropensci/rotl) - an R package that wraps the OpenTree APIs

* [Other libraries](https://github.com/OpenTreeOfLife/opentree/wiki/Libraries-for-working-with-opentree-in-various-languages-(service-bindings-and-wrappers,-etc.)) - packages in R, python, and Ruby developed at a 2014 hackathon


## Software overview

The software is divided into subsystems, each of which has its own github repository.

The main software functions are: 

* corpus management ([peyotl](../../peyotl) repo), access ([phylesystem-api](../../phylesystem-api) repo), and indexing ([oti](../../oti) repo) (see [article](http://dx.doi.org/10.1093/bioinformatics/btv276))
* user-facing web application for tree curation ([opentree](../../opentree) repo)
* supertree methods ([treemachine](../../treemachine) repo, [propinquity](https://github.com/mtholder/propinquity) repo) for making an all-life supertree 
* reference taxonomy construction ([reference-taxonomy](../../reference-taxonomy) repo) and taxonomic name resolver ([taxomachine](../../taxomachine) repo)

The germinator repository and its wiki hold code, tests, and documentation that relate subsystems to one another, or otherwise don't belong to any particular subsystem.

For a list of the repositories with a brief description of each, see [here](http://opentreeoflife.github.io/).

Some of the system-wide documentation of the kind that properly belongs in the germinator repository is currently housed in the [opentree repository wiki](https://github.com/OpenTreeOfLife/opentree/wiki), for historical reasons. Many of these documents cover topics far beyond the web app. It is intended that these documents will move to the germinator repository eventually.

## Nexson

Each tree belongs to a published study, so trees belonging to a study are collected together into a 'Nexson file' for the study.  The Nexson format is central to the architecture. It's derived from [NeXML](http://nexml.org/) and is documented [here](https://github.com/OpenTreeOfLife/phylesystem-api/wiki/NexSON).

## Reference taxonomy

[Reference taxonomy (OTT) documentation](https://github.com/OpenTreeOfLife/reference-taxonomy/wiki)

[Downloads](http://files.opentreeoflife.org/ott/)

## Internal documentation

[Web API testing](https://github.com/OpenTreeOfLife/germinator/blob/master/TESTING.md)

[Propinquity synthetic tree annotations and conflict relations](https://github.com/OpenTreeOfLife/opentree/wiki/Open-Tree-of-Life-APIs-v3)

[Deployment system](https://github.com/OpenTreeOfLife/germinator/blob/add-deploy/deploy/README.md)

[Caching results from common API calls](https://github.com/OpenTreeOfLife/opentree/wiki/Caching-results-from-common-API-calls)

[Phylografter user interviews](https://github.com/OpenTreeOfLife/opentree/wiki/Phylografter-user-interviews)

[Document store requirements gathering](https://github.com/OpenTreeOfLife/opentree/wiki/Document-store-requirements-gathering) prepared in advance of implementing the phylesystem

[Phylogenetic graph for finding a supertree based on ranks](https://github.com/OpenTreeOfLife/opentree/wiki/phylogenetic-graphs)
