Versions of the tree <= 10.4 have omitted extinct taxa. This is basically a hack to deal with the fact that many of them are very crudely placed in the taxonomic hierarchy and not included in any of our curated phylogenetic studies. Including them causes things like the Fungi node in the tree becoming un-browse-able because of having too many children. Ideally, we'd just have the browser view filter these taxa out, but we have not implemented that yet...

MTH has in early Feb, 2019. Implemented an (still not deployed nor thoroughly tested work-around) that entails:
  1. processing OTT to add the _incertae_sedis_ flag to every extinct taxon (as well as adding the extinct flag to non-tips whose descendants are all flagged as extinct or extinct_inherited).

  2. pointing the propinquity configuration to the modified OTT

  3. removing `extinct` and `extinct_inherited` from the propinquity config's `cleaning_flags` property. Those flags should remain in `additional_regrafting_flags` so that extinct taxa that are not in any input phylogeny are not added to to the supertree - this avoids the huge number of Fungi children.

  4. rebuilding the tree

This seems to add some leaves (need to check how many are from changes to the input tree)

Specifics:
  1. propinquity `fossil_taxa` branch on mtholder fork: https://github.com/mtholder/propinquity/tree/fossil_taxa
  2. otcetera `extinct-to-incert-sed` branch on mtholder fork: https://github.com/mtholder/otcetera/tree/extinct-to-incert-sed
  3. peyotl `python3` branch on mtholder fork: https://github.com/mtholder/peyotl/tree/python3
  4. build otcetera
  5. create virtualenv using python 3.6 (or greater probably works)
  6. run:

    otc-taxonomy-parser ott3.0draft6 -E --write-taxonomy=ott3.0.6-extinct-mod 2>err-extinction-mod-3.0.6.txt

  in the parent of the OTT dir (here the parent of `ott3.0draft6`) to create the modified OTT taxonomy flags
  7. point `ott3.0.6-extinct-mod` using `ott = %(home)s/ott/ott3.0.6-extinct-mod` in `~/.opentree`
  8. run propinquity, and don't forget to cross your fingers!
