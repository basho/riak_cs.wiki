## Takeaways

### Things we want people to walk away from the talk thinking:

1. Mere mortals _can_ write apps that take advantage of eventual
consistency.

1. The challenges that even Basho developers face when building on
top of Riak.

1. The power of immutability in large-scale system design.

_Tertiary takeaways_

1. Understanding how deletes work in Riak

1. We didn't use dist erl. 'just because it was there'.

## Potential topics to cover

1. The architecture of Riak CS (stateless proxy, etc.).
1. Basics of large-files
    * talk about how immutability helps
    * maybe frame this in terms of MVCC?
1. Basics of GC
    * multi-dc GC?
    * talk about `delete_mode`
1. Multi-tenancy considerations
    * process pooling as poor man's resource limiting
1. Areas Riak needs to improve for Riak CS
    * improving options for coverage selection
    * 2i w/ limiting, sorting
1. Bending webmachine to be _not_ be RESTful


## Talk Sections

### Introduction
* Introduce ourselves, brief bio blurb.
* Talk about goals for the talk. Emphasize takeaways and that this is not a product shill.
* Talk about our history with CS. Maybe insert a pic of Andy and talk
  about how he kicked it off with the prototype.
  *Funny picture of Andy here*
  [maybe https://yfrog.com/a/img877/9164/8e8jn.jpg]
* Your challenge: Create a system that looks, feels, and works like
S3, but with a very small team and a tight timeline. No
pressure. (Maybe emphasize that we wanted the same operations-ease as
Riak?)
    *Funny picture <here>.*

### Assumptions
* This talk assumes some level of familiarity with Riak. We **will
  not** be covering Riak basics here.

### What is Riak CS?
* High-level description. Show a diagram.
* Architecture. Highlight system aspects we will discuss.
    * stateless proxy
    * no distributed erlang
    * uses Riak for _all_ persistence
    * mention stanchion as something to talk about later
    * makes heavy use of eventual consistency and `{allow_mult, true}`
* Segue into in-depth system aspect topics

### Basics of large-files
* talk about how immutability helps
* maybe frame this in terms of MVCC?
* Can use diagram from webinars to illustrate

S3 is an update-in-place system, with last-write wins
semantics for concurrent writes. Readers should not be
able to finish a version even if its overwritten.

S3 stores objects much bigger than can be put into a single
Riak object. For this reason, a given version of an object
may be spread across multiple blocks.

[Show image of manifest object w/ multiple manifests,
each pointing to a set of blocks. Maybe something like
this: http://cl.ly/image/1f3K123o0v3u]

Versions of a file are identified by UUID. When a GET request is served
the version with the most recent timestamp is chosen to serve the request.
The key for all the blocks of a particular version include the UUID
in the delete once. When an object is updated or deleted, we mark that
version as deleted, and clean up the blocks some time later. We don't
clean them up immediately because they could be being used to serve
read-requests started before the delete or overwrite. We'll be talking
more about garbage collection next.


### Basics of GC
* General process - essentially mark, copy, and sweep (wonder if we shouldn't
use the word 'copy' here, because afaik it has different semantics in runtime
GC)
* Must be mindful of all parties using system and not yank the floor out
from under a user with a slow connection who has been downloading a multi-
Gigabyte file for some time. (Frame this as a design goal, and us
questioning assumptions... Do we need _perfect_ GC? Can we leave some
garbage, or collect too soon?)
* Not perfect. At some point, the owner of a set of credentials must
be responsible for what happens with their account. (Is this re: concurrency
control?)
* multi-dc GC?

*Deletes in Riak*

* talk about `delete_mode`
* explain why we can't use `{delete_mode, keep`} (they show up in 2i $key and
list keys)
* Nice diagram or series of diagrams illustrating the unfortunate case
  where a primary can respond prior to receiving hinted handoff after
  a partition event. Discuss what we did to try and ameliorate this
  race condition.

[This might be tough to explain, but would be really cool if we could
do a good job. Shows just how hard deletes are in an eventually consistent
distributed system.]

### Multi-tenancy considerations
* process pooling as poor man's resource limiting

### Areas Riak needs to improve for Riak CS
* Querying, querying, querying - not just performance, but stability.
* improving options for coverage selection
* 2i w/ limiting, sorting
* Fix for the delete bug
* PR/PW bug?
* MR stability fixes wrt storage calculation (timeouts, 2I backpressure, memory mgmt)
* Already done, but PB client changes so that 2I is a native operation
and not shoehorned through MR.

### Bending webmachine to be _not_ be RESTful

* Lots of `{halt, ...}`
* Webmachine, use this content-length. Trust me.
