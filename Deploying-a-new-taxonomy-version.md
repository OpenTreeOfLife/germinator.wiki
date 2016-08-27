## Update sources if desired

In a reference-taxonomy clone (directory):

    make refresh-ncbi

(Other updates - GBIF, SILVA, etc. - are manual)

## Update additions

Get all additions

    cd {.../}amendments-1
    git pull
    git status | head -1

Then copy the commit id into the Makefile (should be scripted)

## Make a draft

    make

## Check the draft

Open tax/ott/deprecated.tsv and check for a few things:

1. If it's very large - more than a few thousand rows - that could signal a problem with the taxonomy inputs or method.
1. Look at the lines that say 'id-retired'.  These represent OTUs in phylesystem that were formerly mapped, but aren't mapped now.  There are 22 of these in OTT 2.10 and each one has a story.  It's the number is way more than this, that could signal a problem with inputs or method.  It is possible to debug these but it requires knowledge of the code.

## Get final OTT ids

TBD.  Request is in a file in reference-taxonomy/.  Use curl call.  Update commit id again.

## Put taxonomy on files.opentreeoflife.org


## Create taxomachine neo4j database

Recommended: do this on varela: `ssh varela` on your own account, not the 'opentree' account.  The reason to run on varela is that transferring the database file to AWS (devapi, api) is probably faster than transferring from wherever you were thinking of transferring from.

The database creation script (in the taxomachine repository Makefile) looks for the taxonomy in the `ott` directory (or symlink) in the taxomachachine repo.  The following command sets it up:

    cd {.../}taxomachine
    time tar xvf ~opentree/files.opentreeoflife.org/ott/ott2.10/ott2.10draft6.tgz

Takes about a minute.

    git pull
    time make db

`make db` takes about an hour and fifteen minutes on varela.

    time make tarball

## Transfer database tarball to devapi.opentreeoflife.org

Today's date will be in the name of the tarball file, e.g.

      time scp -p taxomachine-20160827.db.tgz devapi:downloads/

This took 20 minutes on a recent attempt.

## Extract the database and restart taxomachine services

    cd ../germinator/deploy
    ./push.sh -c ../../deployed-systems/development/devapi.config install-db downloads/taxomachine-20160516.db.tgz taxomachine

## Sanity check: inspect using taxonomy browser

Visit:

    https://devtree.opentreeoflife.org/taxonomy/browse?id=304358

and explore a little bit, watching out for anything odd-looking.

## Reindex oti

    ./push.sh -c ../../deployed-systems/development/devapi.config install-db downloads/taxomachine-20160516.db.tgz oti
    ./push.sh -c ../../deployed-systems/development/devapi.config index-db

An hour?

## Configure conflict service and restart it

The conflict service looks in ~opentree/repo/reference-taxonomy/service/service.config to find out where the taxonomy and synthetic tree live.

[TBD]

After the links are in place, restart with

    ./push.sh ... smasher

## Create a new synthetic tree and install it on devapi

At this point it is highly desirable to make a new synthetic tree based on the new taxonomy.

Notes elsewhere.

## Try it out

Start the synthetic tree browser

    https://devtree.opentreeoflife.org/

and check for funniness.

## Prepare taxonomy release notes

## Update statistics

## Install everything on api.opentreeoflife.org

## Ensure that all taxonomy sources are archived

    scp -p feed/ncbi/in/taxdump.tgz files:files.opentreeoflife.org/ncbi/ncbi-YYYYMMDD/ncbi-YYYYMMDD.tgz

Then update NCBI_URL in the Makefile to match.

## Commit changes to reference-taxonomy repository, and create a tag
