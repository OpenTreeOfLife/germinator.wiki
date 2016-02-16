**_This is draft documentation for the not-yet-released v3 APIs. Maybe you are looking for the [current API documentation](https://github.com/OpenTreeOfLife/opentree/wiki/Open-Tree-of-Life-APIs)?_**

Methods for resolving taxonomic names to Open Tree of Life Taxonomy identifiers (ott ids), including finding synonyms / honomyms and performing fuzzy string matching (for matching misspelled names). These methods can use information about taxonomic context to limit search scope and thereby improve performance (e.g. 'search only plants').

The base URL for all services:

	https://api.opentreeoflife.org/v3/

This page is part of the [[Open Tree of Life Web APIs]].


| URL                                        | Verb   | Summary                |
| -------------------------------------------|--------|------------------------|
|[`/tnrs/match_names`](#match_names) | POST | Returns a list of potential matches to known taxonomic names. Currently limited to 1000 names passed in the "names" argument. |
|[`/tnrs/autocomplete_name`](#autocomplete_name) | POST | Given a partial (from the beginning) to complete taxonomic name, return a list of potential matches. |
|[`/tnrs/contexts`](#contexts) | POST | Return a list of pre-defined taxonomic contexts (i.e. clades), which can be used to limit the scope of tnrs queries. |
|[`/tnrs/infer_context`](#infer_context) | POST | Return a [taxonomic context](#contexts) given a list of taxonomic names. |

### <a name="match_names"></a>match_names

*Returns a list of potential matches to known taxonomic names. Currently limited to 1000 names passed in the "names" argument.*

```
POST    /tnrs/match_names
```

Accepts one or more taxonomic names and returns information about potential matches for these names to known taxa in OTT. This service uses taxonomic contexts to disambiguate homonyms and misspelled names; a context may be specified using the `context_name` parameter. If no context is specified, then the context will be inferred: the shallowest taxonomic context that contains all unambiguous names in the input set will be used. A name is considered unambiguous if it is not a synonym and has only one exact match to any taxon name in the entire taxonomy.

[Taxonomic contexts](#contexts) are uncontested higher taxa that have been selected to allow limits to be applied to the scope of TNRS searches (e.g. 'match names only within flowering plants'). Once a context has been identified (either user-specified or inferred), all taxon name matches will performed only against taxa within that context.

For a list of available taxonomic contexts, see the [contexts](#contexts) service.

##### Parameters:

*Parameters with bold type definitions are required.*

**```names``` : strings**<br/>
An array of taxon names to be queried. Currently limited to 1000 names.

```context_name``` : string<br/>
The name of the taxonomic context to be searched

```do_approximate_matching``` : boolean<br/>
A boolean indicating whether or not to perform approximate string (a.k.a. "fuzzy") matching. Will greatly improve speed if this is turned OFF (false). By default, however, it is on (true).

```ids``` : strings<br/>
An array of ids to use for identifying names. These will be assigned to each name in the `names` array. If `ids` is provided, then `ids` and `names` must be identical in length.

```include_deprecated``` : boolean<br/>
A boolean indicating whether or not to include deprecated taxa in the search.

```include_dubious``` : boolean<br/>
Whether to include so-called 'dubious' taxa--those which are not accepted by OTT.

*Example command:*

```bash
$ curl -X POST https://api.opentreeoflife.org/v2/tnrs/match_names \
-H "content-type:application/json" -d \
'{"names":["Aster","Symphyotrichum","Erigeron","Barnadesia"]}'
```

*Example result:*    
```json
{
  "governing_code" : "ICN",
  "unambiguous_name_ids" : [ "Barnadesia", "Aster", "Erigeron", "Symphyotrichum" ],
  "unmatched_name_ids" : [ ],
  "matched_name_ids" : [ "Barnadesia", "Aster", "Erigeron", "Symphyotrichum" ],
  "context" : "Asteraceae",
  "includes_deprecated_taxa" : false,
  "includes_dubious_names" : false,
  "includes_approximate_matches" : true,
  "taxonomy" : {
    "weburl" : "https://github.com/OpenTreeOfLife/opentree/wiki/Open-Tree-Taxonomy",
    "author" : "open tree of life project",
    "source" : "ott2.9draft12"
  },
  "results" : [ {
    "id" : "Erigeron",
    "matches" : [ {
      "matched_node_id" : 3486540,
      "synonyms" : [ "Trimorpha", "Erigeron" ],
      "flags" : [ ],
      "ot:ottTaxonName" : "Erigeron",
      "search_string" : "erigeron",
      "matched_name" : "Erigeron",
      "is_synonym" : false,
      "score" : 1.0,
      "unique_name" : "Erigeron",
      "ot:ottId" : 643717,
      "is_deprecated" : false,
      "nomenclature_code" : "ICN",
      "is_approximate_match" : false,
      "rank" : "",
      "is_dubious" : false
    } ]
  }, {
    "id" : "Symphyotrichum",
    "matches" : [ {
      "matched_node_id" : 3485744,
      "synonyms" : [ "Symphyotrichum" ],
      "flags" : [ ],
      "ot:ottTaxonName" : "Symphyotrichum",
      "search_string" : "symphyotrichum",
      "matched_name" : "Symphyotrichum",
      "is_synonym" : false,
      "score" : 1.0,
      "unique_name" : "Symphyotrichum",
      "ot:ottId" : 1058735,
      "is_deprecated" : false,
      "nomenclature_code" : "ICN",
      "is_approximate_match" : false,
      "rank" : "",
      "is_dubious" : false
    } ]
  }, {
    "id" : "Barnadesia",
    "matches" : [ {
      "matched_node_id" : 3472412,
      "synonyms" : [ "Barnadesia", "Barnadesia Mutis" ],
      "flags" : [ ],
      "ot:ottTaxonName" : "Barnadesia",
      "search_string" : "barnadesia",
      "matched_name" : "Barnadesia",
      "is_synonym" : false,
      "score" : 1.0,
      "unique_name" : "Barnadesia",
      "ot:ottId" : 515698,
      "is_deprecated" : false,
      "nomenclature_code" : "ICN",
      "is_approximate_match" : false,
      "rank" : "",
      "is_dubious" : false
    } ]
  }, {
    "id" : "Aster",
    "matches" : [ {
      "matched_node_id" : 3487640,
      "synonyms" : [ "Borkonstia", "Virgulaster", "Conyzanthus", "Aster", "Chlamydites", "Weberaster" ],
      "flags" : [ ],
      "ot:ottTaxonName" : "Aster",
      "search_string" : "aster",
      "matched_name" : "Aster",
      "is_synonym" : false,
      "score" : 1.0,
      "unique_name" : "Aster",
      "ot:ottId" : 5507594,
      "is_deprecated" : false,
      "nomenclature_code" : "ICN",
      "is_approximate_match" : false,
      "rank" : "",
      "is_dubious" : false
    } ]
  } ]
}
```

### <a name="autocomplete_name"></a>autocomplete_name

*Given a partial (from the beginning) to complete taxonomic name, return a list of potential matches.*

```
POST    /tnrs/autocomplete_name
```

Assumes the input is a taxon name that may be incomplete (i.e. the beginning of a taxon name such as 'Ast', which would match 'Astelia', 'Astilbe', 'Aster', 'Asteroidea', 'Asteraceae', 'Astrantia', etc.). If the input string is an exact string match to an existing taxon name, then only the exact match will be returned, (i.e. the input 'Aster' will produce a single result 'Aster').

If name expansion identifies a valid genus name, the results will not include species names from within that genus, but if a trailing space exists in the input following a valid genus name, then species names will be returned. For example, both 'Garcin' and 'Garcinia' will match the genus name 'Garcinia' itself but will not match any species names within the genus, but 'Garcinia ' (note the trailing space) will match all the species in the genus, and 'Garcinia m' with match all species names in Garcinia with a specific epithet that starts with 'm'.

**IMPORTANT NOTE: This service should not be used for general purpose TNRS queries.** It is optimized for and (obviously) intended for use *only* with autocomplete boxes on web forms. For all name matching purposes other than autocompleting name fields on forms, use the [`match_names`](#match_names) service.

##### Parameters:

*Parameters with bold type definitions are required.*

**```name``` : string**<br/>
A string containing a single name (or partial name prefix) to be queried against the db

```context_name``` : string<br/>
The name of the [taxonomic context](#contexts) to be searched

```include_dubious``` : boolean<br/>
A boolean indicating whether or not suppressed taxa should be included in the results. Defaults to false (suppressed taxa are not included).

*Example command:*

```bash
$ curl -X POST https://api.opentreeoflife.org/v2/tnrs/autocomplete_name \
-H "content-type:application/json" -d \
'{"name":"Endoxyla","context_name":"All life"}'
```

*Example result:*    
```json
[ {
  "unique_name" : "Endoxyla (genus in Holozoa)",
  "ot:ottId" : 1098009,
  "is_dubious" : false,
  "is_higher" : true,
  "node_id" : 1380833
}, {
  "unique_name" : "Endoxyla (genus in Nucletmycea)",
  "ot:ottId" : 307183,
  "is_dubious" : false,
  "is_higher" : true,
  "node_id" : 2724733
} ]
```

### <a name="contexts"></a>contexts

*Return a list of pre-defined taxonomic contexts (i.e. clades), which can be used to limit the scope of tnrs queries.*

```
POST    /tnrs/contexts
```

Taxonomic contexts are available to limit the scope of TNRS searches. These contexts correspond to uncontested higher taxa such as 'Animals' or 'Land plants'. This service returns a list containing all available taxonomic context names, which may be used as input (via the `context_name` parameter) to limit the search scope of other services including [match_names](#match_names) and [autocomplete_name](#autocomplete_name).

##### Parameters:

*Parameters with bold type definitions are required.*

*Example command:*

```bash
$ curl -X POST https://api.opentreeoflife.org/v2/tnrs/contexts
```

*Example result:*    
```json
{
  "ANIMALS" : [ "Animals", "Birds", "Tetrapods", "Mammals", "Amphibians", "Vertebrates", "Arthropods", "Molluscs", "Nematodes", "Platyhelminthes", "Annelids", "Cnidarians", "Arachnides", "Insects" ],
  "MICROBES" : [ "Bacteria", "SAR group", "Archaea", "Excavata", "Amoebae", "Centrohelida", "Haptophyta", "Apusozoa", "Diatoms", "Ciliates", "Forams" ],
  "FUNGI" : [ "Fungi", "Basidiomycetes", "Ascomycetes" ],
  "PLANTS" : [ "Land plants", "Hornworts", "Mosses", "Liverworts", "Vascular plants", "Club mosses", "Ferns", "Seed plants", "Flowering plants", "Monocots", "Eudicots", "Rosids", "Asterids", "Asterales", "Asteraceae", "Aster", "Symphyotrichum", "Campanulaceae", "Lobelia" ],
  "LIFE" : [ "All life" ]
}
```

### <a name="infer_context"></a>infer_context

*Return a [taxonomic context](#contexts) given a list of taxonomic names.*

```
POST    /tnrs/infer_context
```

Find the least inclusive [taxonomic context](#contexts) that includes all the unambiguous names in the input set. Unambiguous names are names with exact matches to non-homonym taxa. Ambiguous names (those *without* exact matches to non-homonym taxa) are indicated in results.

##### Parameters:

*Parameters with bold type definitions are required.*

**```names``` : strings**<br/>
An array of taxon names to be queried.

*Example command:*

```bash
$ curl -X POST https://api.opentreeoflife.org/v2/tnrs/infer_context \
-H "content-type:application/json" -d \
'{"names":["Pan","Homo","Mus","Bufo","Drosophila"]}'
```

*Example result:*    
```json
{
  "context_name" : "Animals",
  "context_ott_id" : 691846,
  "ambiguous_names" : [ "bufo", "mus" ]
}
```
