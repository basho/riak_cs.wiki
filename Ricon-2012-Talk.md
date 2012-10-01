## Takeaways

### Things we want people to walk away from the talk thinking:

1. Mere mortals _can_ write apps that take advantage of eventual
consistency.

1. The challenges that even Basho developers face when building on
top of Riak.

1. The power of immutability in large-scale system design.

_Tertiarry takeaways_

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
