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
* Your challenge: Create a system that looks, feels, and works like
S3, but with a very small team and a tight timeline. No
pressure. *Funny picture <here>.*

### Assumptions
* This talk assumes some level of familiarity with Riak. We **will
  not** be covering Riak basics here.

### What is Riak CS?
* High-level description. Show a diagram.
* Architecture. Highlight system aspects we will discuss.
* Segue into in-depth system aspect topics

### Basics of large-files
* talk about how immutability helps
* maybe frame this in terms of MVCC?
* Can use diagram from webinars to illustrate

### Basics of GC
* General process - essentially mark, copy, and sweep
* Nice diagram or series of diagrams illustrating the unfortunate case
  where a primary can respond prior to receiving hinted handoff after
  a partition event. Discuss what we did to try and ameliorate this
  race condition.
* Must be mindful of all parties using system and not yank the floor out
from under a user with a slow connection who has been downloading a multi-
Gigabyte file for some time.
* talk about `delete_mode`
* Not perfect. At some point, the owner of a set of credentials must
be responsible for what happens with their account.
* multi-dc GC?

### Multi-tenancy considerations
* process pooling as poor man's resource limiting

### Areas Riak needs to improve for Riak CS
* Querying, querying, querying - not just performance, but stability.
* improving options for coverage selection
* 2i w/ limiting, sorting
* Fix for the delete bug
* MR stability fixes wrt storage calculation (timeouts, 2I backpressure, memory mgmt)
* Already done, but PB client changes so that 2I is a native operation
and not shoehorned through MR.

### Bending webmachine to be _not_ be RESTful
