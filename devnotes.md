The goal of Kin is to provide a git-like framework to deal with any 
type of dataset. This is realized by having a pluggable architecture 
that supports multiple backends (types of `remotes`, in git terms).

# backends

This section describes how Kin would work for the git-like operations 
on distinct backends.

## POSIX

All operations can be realized with `cp` commands. The `.kin` folder 
contains revisions in `.kin/revisions/` that are analogous to what 
other filesystems do when they support snapshots (usually inside a 
`.snapshots/` folder). Filesystem-specific backends could be 
developed. For example, a backend for ZFS would create "native" 
snapshots instead of using POSIX operations. This could also be 
applicable for networked FS such as CephFS.

 * `push`. Assuming the version to be committed is denoted by 
   `COMMIT`, when a push is done, a `.kin/revisions/COMMIT` folder is 
   created and files are copied to this location, as is.

## RADOS

`.kinstate` has information about the URL and pool for the repo.

There are two modes of operation:

  * "posix-like" where the contents of contents of the kin folder are 
    mirrored to objects, e.g. putting each version in a single object, 
    where the header is the hierarchy (many other alternatives are 
    possible)

  * "bare" (or detached) where the contents of RADOS objects are 
    modified by clients using librados. In this mode of operation, 
    `kin` commands serve to communicate to the backend that a new 
    version should be forked. This can initially be done with pool 
    snapshots.

The above defines two distinct type of backends for RADOS, 
`rados-native` and `rados-posix-like`.

## S3

Similar to the POSIX-like mode of RADOS, but using the S3 API instead 
of RADOS'.

## OpenDAP

Initially, this will be a "dumb" remote having only one version. This 
is mainly to be used to clone into POSIX remotes. For this backend, a 
kin remote is defined by an [OpenDAP 
URL](http://docs.opendap.org/index.php/QuickStart). In the mid-term, 
the goal is to extend one of the OpenDAP implementations (e.g. 
[`pydap`](https://github.com/pydap/pydap)) to support versioning 
features.

# metadata

A KV store is used to store revisions. Each remote materializes this 
DB "natively" (e.g. POSIX uses files, S3 object, etc.). See 

