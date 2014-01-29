# things replicated via realtime

- manifest

# things replicated via fullsync

- manifest
- data blocks

# never replicated

- tombstones
- storage, access

```
-define(ACCESS_BUCKET, <<"moss.access">>).
-define(STORAGE_BUCKET, <<"moss.storage">>).
```

# Always Skipped if configured as that

- user
- bucket

note: needs more documentation on docs.basho.com and survey around gc buckets.

[Garbage Collection](https://github.com/basho/riak_cs/wiki/Object-Chunking-and-Garbage-Collection)