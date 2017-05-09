The current steps for deploying a new tree are at https://github.com/OpenTreeOfLife/germinator/blob/master/new_synthetic_tree.md

@bredelings and @mtholder are working on reimplementation of tm-lite and conflict services focused on:
  1. low RAM requirements,
  2. easy deployment of a new tree, 
  3. flexibility (particularly wrt the conflict service inputs), and
  4. maintainability of the code (particularly wrt treemachine code which was originally the tree synth engine).


## Sketch of desired pipeline
It seems nice for users to be able to see "current", "previous", and "next" versions of the tree.

The schedule would be something like:

  1. frequently: build new candidate release. Visible to users as "next" tree with:
    1. rapidly changing "PATCH" version numbers,
    1. synth output tar ball only stored for current PATCH for a given MINOR version
    1. complete store all needed SHAs for all PATCH versions
    1. serve a diff log from previous MINOR version for each PATCH 
    1. serve a diff log comparing to previous PATCH in this MINOR series
  1. periodically (e.g. monthly or as needed) bump "current" -> "previous" and "next" -> "current"
    1. this freezes the last PATCH what becomes the "current" tree.
    2. the previous "previous" tree is no longer served, but available as an archive.
    3. Usually, this would roll the PATCH version to 0 and increment the MINOR version number. For big 
       changes (or big taxonomy changes) this step would roll MINOR to 0 and increment the MAJOR.
 
## Updating to the next in a PATCH
Redeploying a tree should entail:
  1. building the tree with propinquity
  2. compressing the output
  3. `scp` archive to the api server. 
  4. nudge a private API method to tell the server to check for a new version of the synth tree.


### implementation proposal
#### building and pushing
  1. improve propinquity's version detection to bump to the next