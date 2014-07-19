### Before you start

You will need on your local machine:

1. local repository clones as needed: reference-taxonomy, gcmdr, treemachine, taxomachine, opentree
1. smasher (if building taxonomy)
1. neo4j (if building neo4j databases)

### Prepare a subset taxonomy

There is an old taxonomy in the gcmdr repository, and another at http://files.opentreeoflife.org/ott/aster.tgz, or you can clone the reference-taxonomy repo and do

    git clone git@github.com:OpenTreeOfLife/reference-taxonomy.git
    export TARDIR=$PWD
    pushd reference-taxonomy
    make aster-tarball
    popd

### Prepare a synthetic tree database

Build treemachine:

    git clone git@github.com:OpenTreeOfLife/treemachine.git
    git clone git@github.com:OpenTreeOfLife/gcmdr.git
    pushd treemachine
    ./mvn_cmdline.sh

Clone the gcmdr repo and put the asterales taxonomy (if you created one) in it:

    cd ../gcmdr
    tar xzf ../aster.tgz
    mv aster/*.tsv ???  [TBD]

Build the treemachine database: [INCORRECT LOCATION OF .db DIRECTORY, FIX]

    cp -p ../treemachine/target/*.jar ./
    python run-asterales-example.py 
    tar czf taxomachine.db.tgz treemachine.db
    popd

### Prepare a taxomachine database

Convenient abbreviation:

    git clone git@github.com:OpenTreeOfLife/taxomachine.git
    pushd taxomachine
    alias taxo='java -Xmx10g -XX:-UseConcMarkSweepGC -jar target/taxomachine-0.0.1-SNAPSHOT-jar-with-dependencies.jar

Create the taxomachine database: [the treemachine README](https://github.com/OpenTreeOfLife/taxomachine/blob/master/README.md):

    taxo loadtaxsyn ott aster/taxonomy.tsv aster/synonyms.tsv taxomachine.db
    taxo makecontexts taxomachine.db
    taxo makegenusindexes taxomachine.db
    tar czf taxomachine.db.tgz taxomachine.db

### Choose a machine for deployment

Currently ot17.opentreeoflife.org is reserved for this purpose, but you can run it anywhere you like (any GNU/Linux setup, at least).

### Deploy software

You may want to make your own configuration file(s).  These instructions assume you are using ot17.

    git clone git@github.com:OpenTreeOfLife/opentree.git
    cd opentree/deploy/
    alias deploy='./push.sh -c ../../deployed-systems/asterales/ot17.config'
    deploy

### Deploy treemachine and taxomachine neo4j databases

    deploy push-db treemachine.db.tgz
    deploy push-db taxomachine.db.tgz

### Initialize oti database

    deploy install-db taxomachine.db.tgz oti

### Index the studies (OTI)

    deploy index

### Test

    See files in this repo (otb).

### (Optional) Set up github authorizations