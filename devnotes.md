# metadata

A KV store is used to store revisions. Each remote materializes this 
DB "natively" (e.g. POSIX uses files, S3 object, etc.). See 

# backends

This describes the workflow for each kin command on distinct backends

## POSIX

All operations can be realized with `cp` commands. The `.kin` folder 
contains revisions in `.kin/revisions` that are the same as what other 
filesystems do when having `.snapshots/` folders.

### `push`

Assuming the version to be committed is denoted by `COMMIT`, when a 
push is done, a `.kin/revisions/COMMIT` folder is created and files 
are copied to this location, as is.

## RADOS

`.kinstate` has information about the URL and pool for the repo.

There are two modes of operation:

  * "posix-like" where the contents of contents of the kin folder are 
    mirrored to objects, e.g. putting each version in a single object, 
    where the header is the hierarchy (many other alternatives are 
    possible)

  * "bare" (or detached). Where revisions are used


The above define two distinct backends for RADOS (`rados-native` or 
`rados-posix-like`)

## S3

Similar to `posix-like` mode of RADOS, but using the S3 API instead of 
RADOS'.

## OpenDAP

Initially, this will be a "dumb" remote having only one version. This 
is mainly to be used to clone into POSIX remotes. An OpenDAP repo will 
be defined by

In the long term, the goal is to extend one of the OpenDAP 
implementations (e.g. `pydap`) to support versioning features.
