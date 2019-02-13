Versions of the tree <= 10.4 have omitted extinct taxa. This is basically a hack to deal with the fact that many of them are very crudely placed in the taxonomic hierarchy and not included in any of our curated phylogenetic studies. Including them causes things like the Fungi node in the tree becoming un-browse-able because of having too many children. Ideally, we'd just have the browser view filter these taxa out, but we have not implemented that yet...

MTH has in early Feb, 2019. Implemented an (still not deployed nor thoroughly tested work-around) that entails:
  1. processing OTT to add the _incertae_sedis_ flag to every extinct taxon (as well as adding the extinct flag to non-tips whose descendants are all flagged as extinct or extinct_inherited).

  2. pointing the propinquity configuration 


Specifics:
  1. propinquity branch
  2. otcetera branch
  3. peyotl branch
  4. build otcetera
  5. run 

    otc-taxonomy-parser ott3.0draft6 -E --write-taxonomy=ott3.0.6-extinct-mod 2>err-extinction-mod-3.0.6.txt

