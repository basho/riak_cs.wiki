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

### Multi-tenancy considerations
* process pooling as poor man's resource limiting

### S3 has global bucket names, how we gonna do that?
* Problem: How do we handle globally unique bucket names in an eventually consistent system?
    * Conflict resolution is not adequate. Bad user experience. Can't
    go to a user at a later time and say 'Sorry, you don't really own
    that bucket after all'.
* Answer: stanchion (Find nice pic of stanchions with velvet ropes)
    * Serialize requests through stanchion
    * Only needed for bucket and user account operations

### What was good for us about Riak?
* Low, consistent latency profile. How do we illustrate this? Maybe some customer data?
* Easy scalability
* Configurable r, w, pr, pw, etc. Also not_found setting.
* Pluggable backends, multibackend
* Extra query options

### What was not so good about Riak for us?
* 2I/Listkeys - not just performance, but stability.
    * Do not be fooled. 2I/Listkeys are essentially the same
      thing. Well, not really, but they share 95% of code path.
    * Explain coverage behavior with diagram(s)
    * Illustrate limitations of 2I and listkeys calls using pb client
      API as example. No way to specify limits or do sorting or
      pagination.
* Read-your-writes sorta borked
    * I do not remember the details around this.
    * Also should check with @rdb for status of fix.
* Deletes and understanding deletes is hard
    * talk about `delete_mode`
    * explain why we can't use `{delete_mode, keep`} (they show up in
      2i $key and list keys)
    * Nice diagram or series of diagrams illustrating the unfortunate
      case where a primary can respond prior to receiving hinted
      handoff after a partition event. Discuss what we did to try and
      ameliorate this race condition.
    * This might be tough to explain, but would be really cool if we could do a good job. Shows just how hard deletes are in an eventually consistent distributed system.
     (Completely agree. Helping people understand this would be very
     valuable.)
* LevelDB performance - Compaction stalls, oh my!
* MR timeouts stability fixes during storage calculation when buckets
  become very large

### What are we going to do about it?
* 2I/Listkeys
    * 2I w/ limiting, sorting
    * 2I backpressure
    * Resolve issue where coverage plan may involve extra node
    * Improving options for coverage planning
    * As of 1.2 the PB client changed so that 2I is a native
      operation and not shoehorned through MR.
* MR timeouts and stability
    * better timeout handling
    * 2I backpressure
    * memory mgmt
    * Maybe show PR/Issue github links
* LevelDB
    * Major changes and improvements with Riak 1.2
    * Basho maintains own fork for now
    * We (MVM really) continue to make improvements and search for
      areas to improve.
* Fix for the delete bug
* PR/PW bug fix


### Bending webmachine to be _not_ be RESTful

* Lots of `{halt, ...}`
* Webmachine, use this content-length. Trust me.
