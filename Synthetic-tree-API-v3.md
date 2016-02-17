**_This is draft documentation for the not-yet-released v3 APIs. Maybe you are looking for the [current API documentation](https://github.com/OpenTreeOfLife/opentree/wiki/Open-Tree-of-Life-APIs)?_**

(The following was simply copied and modified from the v2 doc and needs to be reviewed. E.g. should OTT ids be strings? Or should they be changed to integers everywhere else (taxonomy, argus)?)

Methods to access information about and representations of the (current) draft synthetic tree of life. These methods do not accept taxon names as input, but instead require either:
- Open Tree Taxonomy identifiers (OTT ids), which can be determined by using the [taxonomic name resolution services](#tnrs), or
- synthetic tree node ids, which can be determined using various methods such as [mrca](#mrca).

The base URL for all services:

	https://api.opentreeoflife.org/v3/

This page is part of the [[Open Tree of Life Web APIs]].


Detailed descriptions for each method follow below the summary table.

| URL                                        | Verb   | Summary                |
| -------------------------------------------|--------|------------------------|
|[`/tree_of_life/about`](#about_tree) | POST | Return information about the current draft tree itself. |
|[`/tree_of_life/node_info`](#node_info) | POST | Return information about a node in the tree. |
|[`/tree_of_life/mrca`](#mrca) | POST | Return the most recent common ancestor of a set of nodes in the draft tree. |
|[`/tree_of_life/subtree`](#subtree_tree) | POST | Return the complete subtree below a given node. |
|[`/tree_of_life/induced_subtree`](#induced_subtree) | POST | Return the induced subtree on the draft tree that relates a set of nodes. |

### <a name="about_tree"></a>about (tree of life)

*Return information about the current draft tree itself.*

```
POST    /tree_of_life/about
```

Returns summary information about the current draft tree of life, including information about the list of source trees and the taxonomy used to build it.

##### Parameters:

*Parameters with bold type definitions are required.*

```source_list``` : boolean<br/>
Return an ordered list of source trees (default = false)

```synth_id``` : string<br/>
The identifier for the synthesis tree. We currently only support a single draft tree in the db at a time, so this argument is superfluous and may be safely ignored.

*Example command:*

```bash
$ curl -X POST https://api.opentreeoflife.org/v3/tree_of_life/about -H "content-type:application/json" -d '{"source_list":false}'

```

*Example result:*    
```json
{
  "synth_id" : "opentree4.1",
  "root_node_id" : "ott93302",    # in v2 this was an integer
  "num_source_trees" : 484,
  "date_completed" : "2016-02-09 18:14:43",
  "taxonomy_version" : "2.9draft12",
  "num_tips" : 2424255,
  "root_taxon_name" : "cellular organisms",
  "num_source_studies" : 478,
  "filtered_flags" : [ "major_rank_conflict", "major_rank_conflict_inherited", "environmental", "unclassified_inherited", "unclassified", "viral", "barren", "not_otu", "incertae_sedis", "incertae_sedis_inherited", "extinct_inherited", "extinct", "hidden", "unplaced", "unplaced_inherited", "was_container", "inconsistent", "hybrid", "merged" ],
  "root_ott_id" : 93302
}
```

### <a name="node_info"></a>node_info

*Get information about a node in the tree.*

```
POST    /tree_of_life/node_info
```

Returns summary information about a node in the graph. The node of interest may be specified using *either* a node id or an taxon id, **but not both**. If the specified node or OTT id is not in the graph, an error will be returned.

##### Parameters:

*Parameters with bold type definitions are required.*

```node_id``` : string<br/>
The node id of the node of interest. This argument may not be combined with `ott_id`.

```ott_id``` : long<br/>
The ott id of the node of interest. This argument may not be combined with `node_id`.

```include_lineage``` : boolean<br/>
Include the ancestral lineage of the node in the draft tree. If this argument is `true`, then a list of all the ancestors of this node in the draft tree, down to the root of the tree itself, will be included in the results. Higher list indices correspond to more inclusive (i.e. deeper) ancestors, with the immediate parent of the specified node occupying position 0 in the list.

*Example command:*

```bash
$ curl -X POST https://api.opentreeoflife.org/v3/tree_of_life/node_info -H "content-type:application/json" -d '{"ott_id":81461}'
```

*Example result:*    
```json
{
  "synth_data" : {
    "partial_path_of" : {
      "pg_2573_tree5959" : "node1011373"
    },
    "supported_by" : {
      "taxonomy" : "2.9draft12"
    },
    "source_id_map" : {
      "pg_2573_tree5959" : {
        "git_sha" : "c6ce2f9067e9c74ca7b1f770623bde9b6de8bd1f",
        "tree_id" : "tree5959",
        "study_id" : "pg_2573"
      },
      "pg_2822_tree6569" : {
        "git_sha" : "c6ce2f9067e9c74ca7b1f770623bde9b6de8bd1f",
        "tree_id" : "tree6569",
        "study_id" : "pg_2822"
      },
      "taxonomy" : {
        "name" : "ott",
        "version" : "2.9draft12"
      }
    },
    "terminal" : {
      "pg_2822_tree6569" : "ott696271"
    },
    "tip_descendants" : 14302,
    "synth_id" : "opentree4.1"
  },
  "taxon" : {
    "tax_sources" : {
      "irmng" : "1142",
      "worms" : "1836",
      "gbif" : "212",
      "ncbi" : "8782"
    },
    "unique_name" : "Aves",
    "name" : "Aves",
    "rank" : "class",
    "ott_id" : 81461
  },
  "node_id" : "ott81461"    # in v2 this was an integer
}
```

### <a name="mrca"></a>mrca

*Return the most recent common ancestor of a set of nodes in the draft tree.*

```
POST    /tree_of_life/mrca
```

Get the MRCA of a set of nodes on the current draft tree. Accepts any combination of node ids and ott ids as input. Returns information about the most recent common ancestor (MRCA) node as well as the most recent taxonomic ancestor (MRTA) node (the smallest taxon that encompasses the query; the MRCA and MRTA may be the same node). Node ids that are not in the synthetic tree are dropped from the MRCA calculation. For a valid ott id that is not in the synthetic tree (i.e. it is not recovered as monophyletic from the source tree information), the taxonomic descendants of the node are used in the MRCA calculation. Returns any unmatched node ids / ott ids.

##### Parameters:

*Parameters with bold type definitions are required.*

```node_ids``` : strings<br/>
A set of node ids (v2: integers)

```ott_ids``` : ints<br/>
A set of ott ids

```synth_id``` : string<br/>
The identifier for the synthesis tree. We currently only support a single draft tree in the db at a time, so this argument is superfluous and may be safely ignored.

*Example command:*

```bash
$ curl -X POST https://api.opentreeoflife.org/v3/tree_of_life/mrca -H "content-type:application/json" -d '{"node_ids":["ott501678", "ott267845"], "ott_ids":[292466,10101010]}'
```

*Example result:*    
```json
{
  "node_ids_not_in_tree" : [ "ott501678" ],
  "ott_ids_not_in_tree" : [ 10101010 ],
  "nearest_taxon" : {
    "unique_name" : "Aves",
    "name" : "Aves",
    "rank" : "class",
    "ott_id" : 81461,
    "node_id" : "ott81461"
  },
  "synth_id" : "opentree4.1",
  "node_id" : "ott81461"    # in v2 this was an integer
}
```

### <a name="subtree_tree"></a>subtree (tree of life)

*Return the complete subtree below a given node.*

```
POST    /tree_of_life/subtree
```

Return a complete subtree of the draft tree descended from some specified node. The node to use as the start node may be specified using *either* a node id or an ott id, **but not both**. If the specified node is not in the synthetic tree (or is entirely absent from the graph), an error will be returned.

##### Parameters:

*Parameters with bold type definitions are required.*

```node_id``` : string  (v2: int)<br/>
The node id of the node in the tree that should serve as the root of the tree returned. This argument may not be used in combination with `ott_id`.

```ott_id``` : long<br/>
The ott id of the node in the tree that should serve as the root of the tree returned. This argument may not be used in combination with `node_id`.

```synth_id``` : string<br/>
The identifier for the synthesis tree. We currently only support a single draft tree in the db at a time, so this argument is superfluous and may be safely ignored.

*Example command:*

```bash
$ curl -X POST https://api.opentreeoflife.org/v3/tree_of_life/subtree -H "content-type:application/json" -d '{"node_id":"ott803675"}'
```

*Example result:*    
```json
{
  "newick" : "(Gavia_stellata_ott1057044,((Gavia_arctica_ott1085739,Gavia_pacifica_ott651474),(Gavia_immer_ott1057518,Gavia_adamsii_ott90560)))Gavia_ott803675;",
  "synth_id" : "opentree4.1"
}
```

### <a name="induced_subtree"></a>induced_subtree

*Return the induced subtree on the draft tree that relates a set of nodes.*

```
POST    /tree_of_life/induced_subtree
```

Return a tree with tips corresponding to the nodes identified in the input set(s), that is consistent with topology of the current draft tree. This tree is equivalent to the minimal subtree induced on the draft tree by the set of identified nodes. Any combination of node ids and ott ids may be used as input. Nodes or ott ids that do not correspond to any found nodes in the graph, or which are in the graph but are absent from the synthetic tree, will be identified in the output (but will of course not be present in the resulting induced tree). Branch lengths in the result may be arbitrary, and the leaf labels of the tree may either be taxonomic names or (for nodes not corresponding directly to named taxa) node ids.

**WARNING: there is currently a known bug if any of the input nodes is the parent of another, the returned tree may be incorrect.** Please avoid this input case.

##### Parameters:

*Parameters with bold type definitions are required.*

```node_ids``` : strings (v2: longs)<br/>
Node ids indicating nodes to be used as tips in the induced tree

```ott_ids``` : longs<br/>
OTT ids indicating nodes to be used as tips in the induced tree

```synth_id``` : string<br/>
The identifier for the synthesis tree. We currently only support a single draft tree in the db at a time, so this argument is superfluous and may be safely ignored.

*Example command:*

```bash
$ curl -X POST https://api.opentreeoflife.org/v3/tree_of_life/induced_subtree -H "content-type:application/json" -d '{"ott_ids":[292466, 501678, 267845, 666104, 316878, 102710, 176458]}'
```

*Example result:*    
```json
{
  "node_ids_not_in_tree" : [ ],
  "node_ids_not_in_graph" : [ ],
  "ott_ids_not_in_tree" : [ 501678, 176458 ],
  "tree_id" : "opentree4.0",
  "ott_ids_not_in_graph" : [ ],
  "newick" : "(Struthio_ott292466,((Clangula_ott316878,Perdix_ott102710)Galloanserae_ott5839486,(Cinclus_ott267845,Setophaga_ott666104))Neognathae_ott241846)Aves_ott81461;"
}
```