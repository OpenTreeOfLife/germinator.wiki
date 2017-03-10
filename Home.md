# Open Tree of Life: Start here

The goal of the Open Tree of Life project is to summarize and synthesize what is known about the phylogenetic relationships of life on Earth. The input data for the project centers around a corpus of phylogenetic trees, called the 'phylesystem'.  All trees are aligned to a common reference taxonomy (called `OTT` for the Open Tree Taxonomy).  The comprehensive 'synthetic tree' covering all life is created by merging OTT and a well-curated subset of the trees in phylesystem.

This page is an annotated directory of documentation, software, and other products related to the project.

## General

* ['About' page](https://tree.opentreeoflife.org/about/open-tree-of-life) - general information about the project, with a list of personnel and further links.
* [Contact page](https://tree.opentreeoflife.org/contact) - with links to mailing lists and IRC
* ["Synthesis of phylogeny and taxonomy into a comprehensive tree of life"](http://dx.doi.org/10.1073/pnas.1423041112) - PNAS article describing the project.
* [Project blog](http://blog.opentreeoflife.org/)
* [First grant proposal](http://opentree.wikispaces.com/Grant+Proposal)
* [Project Roadmap](OpenTreeRoadmap)

## Web applications
We have web applications for browsing the synthetic tree, browsing the Open Tree Taxonomy (OTT), and a curation application for browsing the phylesystem and imputting published phylogenies.

* [Phylesystem browser and curation tool](https://tree.opentreeoflife.org/curator)
    * [Instructions for submitting phylogenetic trees](https://github.com/OpenTreeOfLife/opentree/wiki/Submitting-phylogenies-to-Open-Tree-of-Life)
* [Synthetic tree browser](https://tree.opentreeoflife.org/)
    * See [PNAS article](http://dx.doi.org/10.1073/pnas.1423041112) for how we made the tree
* [Reference taxonomy (OTT) browser](https://tree.opentreeoflife.org/taxonomy/browse?id=93302)
    * [Description of the reference taxonomy](https://github.com/OpenTreeOfLife/reference-taxonomy/blob/master/doc/README.md)

## Documentation for programmers using the phylesystem and Open Tree services

* Web API
    * [Web API v3 documentation](https://github.com/OpenTreeOfLife/germinator/wiki/Open-Tree-of-Life-Web-APIs)
    * [Web API v2 documentation](https://github.com/OpenTreeOfLife/opentree/wiki/Open-Tree-of-Life-APIs)
* Libraries (service bindings and wrappers, etc.)
    * [The peyotl phylesystem management library](http://opentreeoflife.github.io/peyotl/) - you can use it with the APIs or your own local clone of phylesystem
    * [rotl](https://github.com/ropensci/rotl) - an R package that wraps the OpenTree APIs
    * [Other libraries](https://github.com/OpenTreeOfLife/opentree/wiki/Libraries-for-working-with-opentree-in-various-languages-(service-bindings-and-wrappers,-etc.)) - packages in R, python, and Ruby developed at a 2014 hackathon
* [Tutorials](https://github.com/OpenTreeOfLife/opentree/wiki/Tutorials) - how to do things with the APIs
* Static files
    * [Supertree downloads](http://files.opentreeoflife.org/trees)
    * [Taxonomy downloads](http://files.opentreeoflife.org/ott/)
    * Version 3 (v3) [[Open Tree of Life Web APIs]] - in preparation, not yet 'released'
* Phylesystem API
    * [Phylesystem v1 API](https://github.com/OpenTreeOfLife/phylesystem-api/blob/master/docs/README.md) - not updated to v3 yet, but contains detailed information not found in the main API documentation

## System internals

* [Repository list](http://opentreeoflife.github.io/) - a more complete list of the repositories with a brief description of each
* Phylesystem management
    * [Bioinformatics publication on  phylesystem](http://dx.doi.org/10.1093/bioinformatics/btv276)
    * [peyotl](../../peyotl) - library for phylesystem access and update
        * [peyotl documentation](http://opentreeoflife.github.io/peyotl/)
    * [phylesystem-api](../../phylesystem-api) - Web API for access
    * [oti](../../oti) - phylesystem indexing
    * [Nexson file format](https://github.com/OpenTreeOfLife/phylesystem-api/wiki/NexSON) - each tree belongs to a published study, so trees belonging to a study are collected together into a 'Nexson file' for the study.  The Nexson format is central to the architecture.
    * [NeXML](http://nexml.org/) - XML document format on which Nexson is based.
    * [Document store requirements gathering](https://github.com/OpenTreeOfLife/opentree/wiki/Document-store-requirements-gathering) prepared in advance of implementing the phylesystem
* [opentree](../../opentree) - web application for tree curation and supertree browsing
    * [Phylografter (tree curation) user interviews](https://github.com/OpenTreeOfLife/opentree/wiki/Phylografter-user-interviews)
* Supertree construction methods
    * [propinquity](https://github.com/mtholder/propinquity) - tool for making supertrees
    * [Propinquity documentation: inputs, outputs, how to run](https://github.com/OpenTreeOfLife/propinquity
/blob/master/README.md)
    * [Propinquity synthetic tree annotations and conflict relations](https://github.com/OpenTreeOfLife/opentree/wiki/Conflict-and-synthesis-file-formats)
    * [Phylogenetic graph for finding a supertree based on ranks](https://github.com/OpenTreeOfLife/opentree/wiki/phylogenetic-graphs)
    * [treemachine](../../treemachine) - used to create the synthetic trees up to draftversion4
* Supertree deployment
    * [Building and deploying a new version of the synthetic tree](https://github.com/OpenTreeOfLife/germinator/blob/master/new_synthetic_tree.md)
* Reference taxonomy
    * [reference-taxonomy](../../reference-taxonomy) - taxonomy construction ("smasher")
    * [reference-taxonomy wiki](../../reference-taxonomy/wiki) - taxonomy documentation
    * [taxomachine](../../taxomachine) - taxonomic name resolver (TNRS)
    * [Taxonomy downloads](http://files.opentreeoflife.org/ott/)
* [ArguSON](%22Arguson%22-format)
* System integration
    * [germinator](../) - the germinator repository and its wiki hold code, tests, and documentation that relate subsystems to one another, or that otherwise don't belong to any single subsystem
    * [Web API testing](https://github.com/OpenTreeOfLife/germinator/blob/master/TESTING.md)
    * [Service deployment system](https://github.com/OpenTreeOfLife/germinator/blob/master/deploy/README.md)
    * [Caching results from common API calls](https://github.com/OpenTreeOfLife/opentree/wiki/Caching-results-from-common-API-calls)
* [Building and deploying a new synthetic tree](https://github.com/OpenTreeOfLife/germinator/blob/master/new_synthetic_tree.md)
* [[Deploying a new taxonomy version]]

## Supertree method

 * [Summarizing a taxonomy and multiple estimates of phylogenetic trees](http://phylo.bio.ku.edu/ot/summarizing-taxonomy-plus-trees.pdf)
 * [Pipeline diagram](https://github.com/mtholder/propinquity#sketch)


## Old/deprecated resources
* [Trello board for software development](https://trello.com/board/software/4fb665cce706648863c3cc90) - probably quite rusty
