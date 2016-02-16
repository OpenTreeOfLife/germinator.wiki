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
Return an ordered list of source trees

*Example command:*

```bash
$ curl -X POST https://api.opentreeoflife.org/v3/tree_of_life/about -H "content-type:application/json"  -d '{"source_list":false}'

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
  "tax_sources" : {
    "irmng" : "1142",
    "worms" : "1836",
    "gbif" : "212",
    "ncbi" : "8782"
  },
  "unique_name" : "Aves",
  "name" : "Aves",
  "rank" : "class",
  "ott_id" : 81461,
  "opentree4.1" : {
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
    "tip_descendants" : 14302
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

*Example command:*

```bash
$ curl -X POST https://api.opentreeoflife.org/v3/tree_of_life/mrca -H "content-type:application/json" -d '{"node_ids":["ott501678", "ott267845"], "ott_ids":[292466,10101010]}'
```

*Example result:*    
```json
{
  "node_ids_not_in_tree" : [ "ott501678" ],
  "ott_ids_not_in_tree" : [ 10101010 ],
  "mrca_node_id" : "ott81461",    # in v2 this was an integer
  "nearest_taxon" : {
    "unique_name" : "Aves",
    "name" : "Aves",
    "rank" : "class",
    "ott_id" : 81461,
    "node_id" : "ott81461"
  },
  "synth_id" : "opentree4.1"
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

```tree_id``` : string<br/>
The identifier for the synthesis tree. We currently only support a single draft tree in the db at a time, so this argument is superfluous and may be safely ignored.

*Example command:*

```bash
$ curl -X POST https://api.opentreeoflife.org/v3/tree_of_life/subtree -H "content-type:application/json" -d '{"ott_id":3599390}'
```

*Example result:*    
```json
{
  "tree_id" : "opentree4.0",
  "newick" : "((Icteria_virens_ott998133)Icteria_ott998132,(Xenoligea_montana_ott808917)Xenoligea_ott808918,(Microligea_palustris_ott309808)Microligea_ott757867,(Granatellus_sallaei_ott972938,Granatellus_venustus_ott972935,Granatellus_pelzelni_ott335232)Granatellus_ott335231,(Zeledonia_coronata_ott449580)Zeledonia_ott449581,(((((((Limnothlypis_swainsonii_ott1024615)Limnothlypis_ott1024616,(Protonotaria_citrea_ott285212)Protonotaria_ott285204),(Mniotilta_varia_ott757859)Mniotilta_ott309802),((Vermivora_pinus_ott85247,Vermivora_chrysoptera_ott85249),Vermivora_bachmanii_ott237566,Vermivora_cyanoptera_ott3597221)Vermivora_ott150638),(Parkesia_noveboracensis_ott4132022,Parkesia_motacilla_ott4132023)Parkesia_ott5857352),(((((((Oreothlypis_luciae_ott711624,(Oreothlypis_virginiae_ott759416,(Oreothlypis_ruficapilla_ruficapilla_ott1001290,Oreothlypis_ruficapilla_ridgwayi_ott900162)Oreothlypis_ruficapilla_ott392341)),Oreothlypis_crissalis_ott85251),(Vermivora_celata_lutescens_ott669574)Leiothlypis_celata_ott88835),Leiothlypis_peregrina_ott430151),(Oreothlypis_gutturalis_ott956238,Oreothlypis_superciliosa_ott430147)),((((Geothlypis_poliocephala_ott63586,Geothlypis_aequinoctialis_ott669575),(Geothlypis_philadelphia_ott3597222,Geothlypis_tolmiei_ott3597226)),Geothlypis_velata_ott3597224,Geothlypis_chiriquensis_ott3597227,Geothlypis_auricularis_ott3597223,(Geothlypis_formosa_ott3597225,((Geothlypis_semiflava_ott636992,Geothlypis_speciosa_ott85253),(((Geothlypis_flavovelata_ott63583,Geothlypis_nelsoni_ott63582,Geothlypis_trichas_ott998127),Geothlypis_rostrata_ott375821),Geothlypis_beldingi_ott63581))))Geothlypis_ott998126,((Leucopeza_semperi_ott636990)Leucopeza_ott636993,(Oporornis_agilis_ott659603)Oporornis_ott119886))),(((Dendroica_aestiva_ott3597233,Dendroica_delicata_ott3597229,Setophaga_flavescens_ott3597198,Dendroica_subita_ott3597234,((Setophaga_pharetra_ott3597190,Setophaga_angelae_ott3597191),Setophaga_plumbea_ott3597205),(Setophaga_citrina_ott3597211,(Setophaga_ruticilla_ott285200,((((Setophaga_cerulea_ott3597212,(Setophaga_americana_ott3597189,(Setophaga_pitiayumi_graysoni_ott5861001)Setophaga_pitiayumi_ott3597201)),Setophaga_tigrina_ott3597199),Setophaga_kirtlandii_ott3597203),(((((((Setophaga_nigrescens_ott3597216,Setophaga_graciae_ott455853),((Setophaga_virens_ott3597195,Setophaga_chrysoparia_ott3597192),(Setophaga_townsendi_ott3597215,Setophaga_occidentalis_ott3597213))),(Setophaga_adelaidae_ott3597207,(Setophaga_subita_ott3597204,Setophaga_delicata_ott3597206))),(Setophaga_discolor_ott3597197,(Setophaga_vitellina_vitellina_ott478049,Setophaga_vitellina_crawfordi_ott478050)Setophaga_vitellina_ott3597196)),(Setophaga_palmarum_ott3597202,((Setophaga_pinus_ott3597210,Setophaga_pityophila_ott3597214),(Setophaga_dominica_ott3597194,(Setophaga_coronata_auduboni_ott870781,Setophaga_coronata_coronata_ott349904,Setophaga_coronata_nigrifrons_ott870775,Setophaga_coronata_goldmani_ott870777)Setophaga_coronata_ott3597200)))),Setophaga_caerulescens_ott3597187),(Setophaga_magnolia_ott3597209,((Setophaga_fusca_ott3597193,Setophaga_castanea_ott3597188),((Setophaga_pensylvanica_ott3597208,Setophaga_striata_ott60236),(Setophaga_petechia_eoa_ott22856,Setophaga_petechia_melanoptera_ott22846,Setophaga_petechia_erithachorides_ott612070,Setophaga_petechia_cienagae_ott328790,Setophaga_petechia_aurifrons_ott862432,Setophaga_petechia_aestiva_ott612073,Setophaga_petechia_cruciana_ott22834,Setophaga_petechia_rhizophorae_ott328778,Setophaga_petechia_peruviana_ott22849,Setophaga_petechia_xanthotera_ott328787,Setophaga_petechia_babad_ott328784,Setophaga_petechia_petechia_ott612062,Setophaga_petechia_bartholemica_ott22837,Setophaga_petechia_chrysendeta_ott328781,Setophaga_petechia_gundlachi_ott22853,Setophaga_petechia_albicollis_ott22840,Setophaga_petechia_castaneiceps_ott872016,Setophaga_petechia_ruficapilla_ott22843,Setophaga_petechia_aequatorialis_ott853391,Setophaga_petechia_paraguanae_ott328794,Setophaga_petechia_aureola_ott790184)Setophaga_petechia_ott612066))))))),Dendroica_flavescens_ott3597236,Setophaga_pictus_ott5859946)Setophaga_ott666104,(Catharopeza_bishopi_ott335225)Catharopeza_ott335224),((Basileuterus_cinereicollis_pallidulus_ott508022)Basileuterus_cinereicollis_ott508023,(Basileuterus_luteoviridis_striaticeps_ott5625,Basileuterus_luteoviridis_euophrys_ott578348,Basileuterus_luteoviridis_luteoviridis_ott5626)Basileuterus_luteoviridis_ott1034069,(Basileuterus_coronatus_regulis_ott508024)Basileuterus_coronatus_ott508025,Basileuterus_basilicus_ott405179,Basileuterus_chlorophrys_ott301266,Basileuterus_signatus_ott1034068,Basileuterus_nigrocristatus_ott5620,Basileuterus_bivittatus_ott994339,Basileuterus_chrysogaster_ott384910,Basileuterus_leucophrys_ott317448,Basileuterus_leucoblepharus_ott292918,Basileuterus_conspicillatus_ott384904,Basileuterus_flaveolus_ott865397,Basileuterus_fulvicauda_ott357657,Basileuterus_fraseri_ott384906,Basileuterus_rivularis_ott817143,Basileuterus_griseiceps_ott3597218,Basileuterus_ignotus_ott3597219,Myiothlypis_griseiceps_ott3599568,(((((Myiothlypis_leucoblepharus_ott3599810,Myiothlypis_flaveolus_ott3599765),Myiothlypis_leucophrys_ott3599780),((Myiothlypis_fulvicauda_ott3599607,Myiothlypis_rivularis_ott3599526),(Myiothlypis_nigrocristatus_ott3599882,Myiothlypis_signatus_ott3599512))),Myiothlypis_luteoviridis_ott3599766),(Myiothlypis_bivittatus_ott3599828,((Myiothlypis_fraseri_ott3599779,Myiothlypis_coronatus_ott3599881),(Myiothlypis_cinereicollis_ott3599528,Myiothlypis_conspicillatus_ott3599392)))),((((((Cardellina_rubra_ott3597183,Cardellina_versicolor_ott3597184),Cardellina_rubrifrons_ott1061912),Cardellina_pusilla_ott3597185),Cardellina_canadensis_ott3597182)Cardellina_ott5266838,(Myioborus_castaneocapillus_ott315418,Myioborus_pictus_ott285205,((Myioborus_brunniceps_ott859999,((Myioborus_torquatus_ott992006,(Myioborus_pariae_ott992008,(Myioborus_albifacies_ott659607,(Myioborus_cardonai_ott992007,Myioborus_castaneocapilla_ott3597186)))),(Myioborus_flavivertex_ott992009,(Myioborus_albifrons_ott85245,(Myioborus_melanocephalus_ott315419,Myioborus_ornatus_ott449735))))),Myioborus_miniatus_ott859998))Myioborus_ott886174),((((Basileuterus_melanogenys_ott384916,Basileuterus_belli_ott410568),(Basileuterus_rufifrons_mesocrysus_ott1034067)Basileuterus_rufifrons_ott1034070),(((Basileuterus_culicivorus_austerus_ott508026,Basileuterus_culicivorus_azarae_ott289272,Basileuterus_culicivorus_auricapilla_ott813148,Basileuterus_culicivorus_culicivorus_ott289274,Basileuterus_culicivorus_flavescens_ott289268)Basileuterus_culicivorus_ott508027,Basileuterus_hypoleucus_ott384914),(Basileuterus_trifasciatus_ott384908,(Basileuterus_tristriatus_auricularis_ott1034074)Basileuterus_tristriatus_ott117643))),Basileuterus_lachrymosus_ott3597220)))))),(Helmitheros_vermivorum_ott860003)Helmitheros_ott886630),(Seiurus_aurocapilla_ott285207)Seiurus_ott285213,(Teretistris_fernandinae_ott449562,Teretistris_fornsi_ott3597217)Teretistris_ott808916)Parulidae_ott3599390;"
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
