As of 2020 May 7, the machines we use (all with .opentreeoflife.org as the domain)

| alias | hostname | hosting | notes |
|------:|----------|---------|-------|
| | ot71 | AWS | ubuntu 24.04 will be tree once it is working | 
| tree  | ot52     | AWS     | primary frontend |
| api   | ot54     | AWS     | primary backend. Otcetera deployed, fwds to otindex and phylesystemapi. Debian |
| otindex | ot45 | AWS | Otindex, Ubuntu |
| phylesystemapi | ot67 | AWS | PhylesystemAPI, caching |
| devtree  | ot65     | AWS     | code-testing frontend. Debian |
| devapi   | o50     | AWS     | code-testing backend. Otcetera deploye, fwds to devotindex and dev phylesystemapi. Debian |
| devotindex | ot55 | AWS | dev sandbox for otindex. Debian |
| devphylesystemapi | ot62 | AWS | PhylesystemAPI, caching. Debian |
| ot58 | ot58 | AWS | Ansible Deploy Dev (KAC) Debian **No longer needed?**|
| prevfiles | | MIT | serves some static artifacts **No longer used** |
| nexttree | ot37 | KU | soon to be _nexttree_ front+back end showing next candidate release of the tree| 
| aves | ot38 | KU | dev machine for MTH |
| | ot39 | KU | dev machine for BDR  + KAC|
| files | ot40 | KU | |
| legumes | ot46 , ot68       | KU     | MTH dev machine (opentree user not installed) |
| backup | - | AWS | S3-backed static site https://opentreeoflifebackup.org/

Some old machines that are still online
| alias | hostname | hosting | notes |
|------:|----------|---------|-------|
| ot58 | ot58 | AWS | Ansible Deploy Dev (KAC) Debian **No longer needed?**|
| prevfiles | | MIT | serves some static artifacts **No longer used** |