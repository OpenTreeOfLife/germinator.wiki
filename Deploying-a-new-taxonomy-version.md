1. Try out a release candidate
1. Do a release

# Try out a release candidate

## Update version information

In the Makefile, update WHICH to a new draft, or to a new version draft 1.  If updating to a brand new version, also update PREV_WHICH and remove tax/prev_ott/:

    rm -rf tax/prev_ott

## Update sources if desired

(Optional) In a reference-taxonomy clone:

    make refresh-ncbi

(Other updates - GBIF, SILVA, etc. - are manual)

## Update additions

Get all additions

    make refresh-amendments

## Make a draft

    make ott

## Check the draft

Open tax/ott/deprecated.tsv and check for a few things:

1. If it's very large - more than one or two thousand rows - that could signal a problem with the taxonomy inputs or method.
1. Look at the lines that say 'id-retired'.  These represent OTUs in phylesystem that were formerly mapped, but aren't mapped now.  There are 22 of these in OTT 2.10 and each one has a story; if all goes well there really is no appropriate node in the new taxonomy to map these ids to, but as often as not these reflect some kind of error.  If the number is way more than about 20, that could signal a problem with inputs or method (e.g. Mammals wrongly placed under Magnoliophyta).  It is possible to debug these, but it requires knowledge of the smasher code.

## Get final OTT ids

If a block of new ids has not (yet) been reserved, the number of new ids required is stored in new_taxa/need_ids.json.

To allocate a range of ids - AUTOMATION NEEDED - stop the webapp, refresh the amendments-1 clone, manually edit next_ott_id.json, commit and push, and relaunch the webapp (a new deployment is needed to refresh the clones that drive the phylesystem-api).

If a block of new ids has been reserved, the range should be put in file new_taxa/range.json.  After smasher runs and the new ids get used, the id assignments will be stored in file new_taxa/addition-*-*.json.

## Generate taxonomy with final OTT ids

    make works

If `make works` generates an addition request (need_ids.json), something is wrong; you'll need to repeat the "get final OTT ids" and "update additions" steps.  But this shouldn't happen.

## Put taxonomy on files.opentreeoflife.org

This supposes version 2.10 and draft 6; substitute as needed.  If the directory ott2.10 doesn't exist on files.opentreeoflife.org, you'll have to create it.

    time scp -p tarballs/ott2.10draft6.tgz files:files.opentreeoflife.org/ott/ott2.10/

(about a minute.)

## Create taxomachine neo4j database

Recommended: do this on varela.csail.mit.edu. `ssh varela` to log in to your own account, not the 'opentree' account.  The reason to run on varela is that transferring the database file to AWS (devapi, api) is probably faster than transferring from wherever you were thinking of transferring from.

The database creation script (in the taxomachine repository's Makefile) looks for the taxonomy in the `ott` directory (or symlink) in the taxomachachine repo.  The following command sets up an `ott` directory; run it from a taxomachine clone:

    cd {.../}taxomachine
    time tar xvf ~opentree/files.opentreeoflife.org/ott/ott2.10/ott2.10draft6.tgz

(Takes about a minute.)

Now create the neo4j graph database for taxomachine.

    git pull
    time make db

(`make db` takes about an hour and fifteen minutes on varela.)

Create tarball of the graph db (about 25 minutes):

    time make tarball

## Transfer database tarball to devapi.opentreeoflife.org

Today's date will be in the name of the tarball file, so use that in an `scp` command, e.g.

      time scp -p taxomachine-20160827.db.tgz devapi:downloads/

(This took 20 minutes on a recent attempt.)

## Extract the database and restart taxomachine services

Back to your local machine now (not varela):

    cd ../germinator/deploy
    ./push.sh -c ../../deployed-systems/development/devapi.config install-db downloads/taxomachine-20160827.db.tgz taxomachine

(about 11 minutes)

## Sanity check: inspect using taxonomy browser

Visit:

    https://devtree.opentreeoflife.org/taxonomy/browse?id=304358

and explore a little bit, watching out for anything odd-looking.

## Reindex oti

    ./push.sh -c ../../deployed-systems/development/devapi.config install-db downloads/taxomachine-20160827.db.tgz oti
    ./push.sh -c ../../deployed-systems/development/devapi.config index-db

again substituting today's date for 20160827.

(An hour?)

## Configure conflict service and restart it

The conflict service looks in ~opentree/repo/reference-taxonomy/service/ for the taxonomy and synthetic tree.  The taxonomy is expected to be called `taxonomy` and the synthetic tree `synth.tre`.  These can be symbolic links.

Since the taxonomy doesn't otherwise reside on devapi (or api), it's necessary to download it from http://files.opentreeoflife.org/ott/ott2.10/ott2.10.tgz (or wherever), and unpack it.  Since it unpacks as `ott`, do `ln -s ott taxonomy`.

After the links are in place, restart with

    ./push.sh ... smasher

## Create a new synthetic tree and install it on devapi

At this point it is highly desirable to make a new synthetic tree based on the new taxonomy.

Notes elsewhere.

## Flush the web2py cache

Certain pages are cached by web2py.  To flush the cache and force new versions to be seen, simply restart apache.

    ./push.sh -c ../../deployed-systems/development/devapi.config apache

## Try it out

Start the synthetic tree browser

    https://devtree.opentreeoflife.org/

and check for funniness.

# Do a release

## Prepare taxonomy release notes

In germinator repo.

## Update statistics

In opentree repo.

## Install everything on api.opentreeoflife.org

The copy and push.sh commands are same as above, but with 'api' substituted for 'devapi'.

## Ensure that all taxonomy sources are archived

    scp -p feed/ncbi/in/taxdump.tgz files:files.opentreeoflife.org/ncbi/ncbi-YYYYMMDD/ncbi-YYYYMMDD.tgz

Then update NCBI_URL in the Makefile to match.

## Commit and push changes to reference-taxonomy repository, and create a tag

## Make the new taxonomy current

Remove the ott/current directory and ... [TO BE WRITTEN]

Also rename ott2.10draft6.tgz to ott2.10.tgz
