### Before you start

You will need on your local machine:

1. local repository clones as needed
1. neo4j (if building neo4j databases)
1. smasher (if building taxonomy)

### Prepare a taxonomy

There is an old taxonomy in the gcmdr repository, or you can check out the reference-taxonomy repo and do 'make test' (?).

### Prepare a synthetic tree database

Do this in the gcmdr repo:

    python run-asterales-example.py 

    tar czf taxomachine.db.tgz treemachine.db

### Prepare a taxomachine database

(TBD, probably described in the README for the taxomachine repo?)

    alias taxo='java -Xmx10g -XX:-UseConcMarkSweepGC -jar target/taxomachine-0.0.1-SNAPSHOT-jar-with-dependencies.jar
From (here)[https://github.com/OpenTreeOfLife/taxomachine/blob/master/README.md]:
    taxo loadtaxsyn ott aster/taxonomy.tsv aster/synonyms.tsv taxomachine.db
    taxo makecontexts taxomachine.db
    taxo makegenusindexes taxomachine.db
    tar czf taxomachine.db.tgz taxomachine.db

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