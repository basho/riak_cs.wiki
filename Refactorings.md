# Refactoring Ideas

This is an informal page at the moment, just a list of things that
can be improved.

## Major reorganization

There is a currently some copy-paste-edit code shared between Riak CS and Stanchion. This is
starting to become a maintenance nightmare. I (Reid) have tried three approaches to (quickly) rectify this,
but it's become clear that it is not a trivial task. I think creating a separate [Riak CS Core](https://github.com/basho/riak-cs-core) repo is the way to go, but there is not yet a clear list of modules that should go there. The basic (though still evolving) idea of the code breakdown might be something like this:

---

__Riak CS Core__:

Library code for large files, ACLs and auth. The functions/fsms/servers will explicitly take Riak pids, so each application (RCS & Stanchion) will maintain their own poolboy pools. It would be nice (though perhaps not possible) if this code did _not_ assume an s3 API, but just large file storage on Riak in general.

__Riak CS__:

* Riak CS supervisor structure
* poolboy pools
* s3 webmachine modules
* (maybe) stanchion client? (or would this go in stanchion repo, or it's own client repo?)

__Stanchion__:

* Stanchion supervisor structure
* poolboy pools
* stanchion webmachine code
* (maybe) stanchion client? (or would this go in stanchion repo, or it's own client repo?)

## FSM refactorings

Compared to the [GC Daemon FSM](https://github.com/basho/riak_moss/blob/master/src/riak_cs_gc_d.erl), some of the other FSMs are a bit hard to follow, and have functions that are far too large.