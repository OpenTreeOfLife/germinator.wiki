_this is work in progress_

This page gives information for users of the Open Tree of Life v2 web API regarding the transition to v3.

Full documentation for the v3 web API is here: [[Open-Tree-of-Life-Web-APIs]]

## Discontinued features:

* all graph/ methods are discontinued, not available even under their v2/ URLs, with no replacement

## Incompatible changes in parameters and results

* synthetic tree node ids are written as strings instead of integers

## New features

* `include_children` boolean parameter to taxonomy/taxon and `children` (list of taxon descriptions similar to `include_lineage`) in result

## Things we are considering

* parameter and output field names normalized.
    * "ott_id" rather than "ottID" (in taxonomy/taxon) and "ot:ottId" (in tnrs/ methods)
    * "tax_rank" rather than "rank" (in taxonomy/taxon)
    * "name" or "tax_name" rather than "ot:ottTaxonName" (Arguson currently uses "name")
    * but note that the phylesystem methods use camelCase ... that's unfortunate
* what else?  see [google doc](https://docs.google.com/document/d/1HTDZijGVWCT2ZKbalRMXvYeiPmYDralyMzFRQHuqsTc/edit#heading=h.4ivkyme9dyfw)
