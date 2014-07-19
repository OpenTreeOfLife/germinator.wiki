### Prepare a taxonomy

There is an old one in the gcmdr repository, or you can check out the reference-taxonomy repo and do 'make test' (?).

### Prepare a synthetic tree

Do this in the gcmdr repo:

    python run-asterales-example.py 

Suppose for the commands below that the tarball is 'treemachine.db.tgz'.

### Prepare a taxomachine database

(TBD, probably described in the README for the taxomachine repo?)

Suppose for the below that the tarball is 'taxomachine.db.tgz'.

### Choose a machine for deployment

Currently ot17.opentreeoflife.org is reserved for this purpose, but you can put it anywhere you like (any GNU/Linux setup, at least).

### Deploy software

You may want to make your own configuration file(s).  These instructions assume you are using ot17.

    cd opentree/deploy/

### Deploy treemachine and taxomachine neo4j databases

    ./push.sh -c ../../deployed-systems/asterales/ot17.config push-db treemachine.db.tgz
    ./push.sh -c ../../deployed-systems/asterales/ot17.config push-db taxomachine.db.tgz

### Deploy oti database

    ./push.sh -c ../../deployed-systems/asterales/ot17.config install-db taxomachine.db.tgz oti

### Index the studies

    ./push.sh -c ../../deployed-systems/asterales/ot17.config index

### Test

    See files in this repo (otb)