## This page is Deprecated

This page has been subsumed by [Object Chunking and Garbage Collection](https://github.com/basho/riak_moss/wiki/Object-Chunking-and-Garbage-Collection/)

# Large-File Process Responsibilities

There are three types of processes involved in
large-file get/put/delete. They're responsibilities
are detailed below.

## Coordinator FSM

There is a coordinator FSM for each
of get/put/delete. This FSM is responsible
for keeping track of which blocks remain to
be retrieved/written/deleted by a group of
gen_servers, and for communicating back
to the original caller. It's goals are
similar to the Riak get/put/delete
FSMs. This FSM only concerns itself
with the "active manifest", and should
not have knowledge of siblings or manifests
with other UUIDs. The coordinator FSM
is also responsible for launching the
other two types of processes.

## Manifest FSM

The manifest FSM is responsible for
get/put/delete'ing manifests from Riak
(or coordinating a gen_server to do this),
and for keeping track and acting on manifest
siblings and "other" UUIDs. It does this
so that the coordinator FSM doesn't
have to concern itself with these things.
This FSM will do things like spawn GC
when it comes across manifests that haven't
been deleted or whose deletion processes
appear to have died, and for making
sure that things written back to Riak
always include the correct vector clock

## Blocks gen_server

The blocks gen_server is a simple wrapper
around `riakc_pb_socket` that has knowledge
of how to reply to the coordinator FSM
and how to turn block identifiers
into Riak BKeys.