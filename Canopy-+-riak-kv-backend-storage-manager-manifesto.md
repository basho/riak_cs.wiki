Canopy + Riak KV backend storage manager manifesto
==================================================

SLF: This is just a maybe/maybe-not crazy idea.  No decisions made,
     though there's general agreement that we need to spend more
     time looking at the issue.  (2012-03-01)

2012-03-01 Thursday 30 minute meeting to discuss current LevelDB
pain, meeting notes:

* Scott's tests likely don't show the result of Bitcask merge overhead.
  - Good point, Dizzy.  Scott will try to work on getting merges to
    happen and measure their impact.
* Yes, there appears to be a LevelDB bottleneck.  Is it bad enough
  to warrant action now instead of waiting until after 1.0.
  - No answers yet, more study required
* What about testing the now-deprecated file system backend,
  `riak_kv_fs_backend.erl` in the same way multi-backend scheme?
  - Scott will try later today.
    **UPDATE:** SLF: Early results for write-only workload: the FS backend
    is only slightly slower than bitcask and only slight more jitter.
    See results at the end of the benchmark recipe gist (mentioned below)
* Greg wondered (privately to Scott who asked more broadly) about CouchDB's b-tree implementation
  and if it might be suitable for the bulk data.
  - This sounds mostly-crazy, but might be worth measuring to be sure(?)
* WiredTiger was put forth
  - No one has confidence that it will be production ready for a launch end of the Month
* A testing recipe to measure effects on different systems than Scott's
  home lab would be good.
  - Scott will write up a summary of his lab system's hardware details
  and testing methodology.  At least a couple of participants said that
  they hoped to have time over the weekend to try to reproduce the
  results that Scott is seeing.
  **UPDATE:** SLF: My test notes & recipe are now at: 
  https://gist.github.com/64ab383c32f97724f1d5
  - Gist used during the conference call, summarizing the MOSS file
  upload behaviors that Scott has been seeing:
  https://gist.github.com/32d91dbb137adf68e85a

The manifesto....
-----------------

I believe that the eleveldb backend cannot be used as-is for Canopy.

It may or may not be feasible to hack around eleveldb's worst warts by
using the multi-backend to have separate eleveldb instances for Canopy
metadata (e.g., object manifest records, user records) and Canopy
object data (i.e, raw object chunks @ 1MB or 4MB or whatever we
finally settle on).

It's quite possible that other problems with eleveldb, even when
segregating object data @ 4MB or 8MB into a separate eleveldb
instances may not be good enough.  Problems include:

* Shared compaction thread
* Hundreds of thousands of SST files in a single file system
  directory
* LevelDB "MANIFEST" files may get too large?
* Not much control over fdatasync and msync usage in LevelDB's guts.

I propse a new Riak KV backend that is tailored specifically for use
with Canopy.  A strawman proposal follows.


A new backend strawman
----------------------

Goals:

* Tight coupling of the backend with known Canopy read & write
  patterns.
* Make riak_kv's hashing aware of the backend's preferred usage
  pattern.
* Make riak_kv's get & put operations aware of the backend's
  capabilities and allow Canopy to exploit them, e.g. read-ahead
  and fsync hints/control
* Use file system layout that matches Canopy's use patterns:
  - Chunks are written exactly once and never updated.
  - Chunks are typically read in sequential order, usually for
    streaming the entire file back to the S3 client.
* (stretch) Make replication more efficient by denormalizing/duplicating
  metadata for quicker access.
* (stretch) Make active anti-entropy more efficient for the same
  reasons as full sync's case.


Implementation ideas: above the storage manager layer
-----------------------------------------------------

* Don't be afraid of the multi-backend.

We'll probably need the multi-backend, though it'll need some
adjustments.  For example, for better or for worse, AT&T's Canopy
Riak KV cluster is also the same Riak cluster used for production
mHealth applications.  Though we want to make Riak KV work better with
Canopy, it probably isn't a good idea to make a Canopy Riak cluster
unusable for non-Canopy Riak applications.

* Riak KV knows at least some details about the storage manager's preferences

Right now, the multi-backend requires a bucket property to specify the
non-default backend.  That won't work well with Canopy's current
design: for each S3 bucket, Canopy creates two KV buckets.  It isn't
feasible to store per-bucket properties for hundreds of thousands of
KV buckets in Riak Core's ring.

The multi-backend could use bucket name prefixes for making backend
choices.  Using the current names (which we may wish to change), KV
buckets with prefixes "object:" and "block:" would want to have
different real backends chosen.

* Don't be afraid of custom hash functions

Also, we'd likely want to have a custom hash function that's also
aware of those prefixes and other details of Canopy key naming
conventions.  For example, allow hashing for all chunks of an object
in range 1-100 to be mapped to the same preflist.  This would allow
the same vnodes to be able to decide to store these related chunks
"together".

We also need to avoid the same 1-1 mapping of bucket name to something
stored in Riak Core's ring.

It will be important to keep the hashing function and the strawman
storage manager's parameters very tightly in sync.

* Don't be afraid of new KV options to existing queries

What if we wanted to advise a vnode that we're requesting block N of a
sequence of chunks and that it's quite likely that we'll be requesting
blocks N+1, N+2, ... N+x blocks in the near fugure?

What if we wanted to add a "witness read" option, i.e. get a key's
checksum but not the key's full value blob?

What if Canopy wanted to signal to KV that it has just written the
final chunk for a file and that KV may wish to use fsync(2) and/or
other necessary housekeeping?

Bummer, #riak_kv_get_req_v1{} doesn't have an options list.  (Nor does
mget's record).  Hooray, #riak_kv_put_req_v1{] does.  Bummer, the
listkeys-flavored records do not.


Implementation ideas: the storage manager
-----------------------------------------

This idea is similar in spirit to the now-deprecated
`riak_kv_fs_backend.erl`.  The big differences would be:

* With awareness of key formats for Canopy chunk data, store
  contiguous sequences of chunk KV pairs in a single file in the file
  system.
* An optimization: Put additional metadata for all chunks at the end(?)
  of the file. 

Canopy's object chunk BKeys are currently named something like this:

    {<<"blocks:S3BucketName">>, sext:encode({S3ObjName, ChunkNum, S3ObjUUID})}

I think that we should change it to something like this, but the
actual implementation is up for debate:

    {<<"b:S3BucketName">>, fixed_len_encoding({S3ObjUUID, ChunkNum})}

As long as the S3ObjUUID and chunk number convention is agreed upon
(and stable!) between Canopy, the Riak Core hashing function, and this
Riak KV strawman storage manager, then the storage manager will have
all the info it needs to store `{S3ObjUUID,ChunkNum}`,
`{S3ObjUUID,ChunkNum+1}`, ... contiguously.

The number of contiguous chunks for a single would be large,
e.g. 64-256.  For a Canopy-chosen chunk size of 1MB to perhaps 8MB,
that would create files of sizes up to 64-1024MB.

I'd like to see the starting offset for a chunk be fixed:
i.e. comptutable without any other disk I/O other than open(2) and a
single pread(2).

If chunks are written out-of-order, no problem.  Let the file system
have holes.  If the backend reads a hole, then it knows that the key
doesn't exist.

If you're writing up to N chunks in a file, then when you've written
all N, you can do useful things like:

* Write cached info (e.g. value blob checksums, perhaps riak_object
  metadata dictionary?) to a trailer record.  If the trailer is easy
  to find (`open(2)` + `pread(2)`), then fullsync & anti-entropy don't have
  to read entire 64-1024MB file to find the metadata that they need.
* Use `fsync(2)` to flush the entire file to disk, if the client needs
  such stability.

If the put op includes a "last chunk" hint, then the above steps can
also be taken: we know this is the last chunk.

Any missing footer isn't fatal: it just means that (worst case) a full
file scan is required to fetch the desired metadata.

It may be useful to append something to the big file name to indicate
to someone only using `readdir(2)` that a footer is present.  (See
below.)

Other considerations
--------------------

Canopy chunks are only ever written once.  They are never modified.
If an S3 client overwrites the same object, Canopy will choose a
different UUID for naming the new object's blocks.  As a result, we
don't have to worry about overwriting any chunk's data.

This a not strictly an append-only file structure.  Instead, it's a
write-once file structure.  (Including writing a missing footer
record.)

List keys would be similar to the old fs-backend's strategy: `readdir(2)`
scans on one or more file system directories.  We'd also need a
`stat(2)` call to check the file size to determine if there's a footer,
which would tell us that the big file is full and thus we know all the
chunk numbers inside.  That `stat(2)` may be onerous.  So, instead, we
may want to rename the file after the footer is written, so that info
from `readdir(2)` is sufficient to tell us that a footer exists & thus
now many chunks are present?

It's highly likely that the OS page cache will be able to keep all
pages necessary for `readdir(2)` to avoid hitting disk.  If we needed
`stat(2)` info also, even for several petabytes of local storage,
keeping the inode data all in memory should be feasible.  Though it
might require actively `stat(2)`'ing all files periodically to keep
those pages from being evicted?

The chunks are quite likely going to be written in the same order as
chunk numbers themselves.  Most discontinuites will likely be due to
parallel S3 uploads of different parts of the S3 object.  If there are
4 uploads, then chunks in the range 0%-25% will be written
sequentially, 26-50% sequentially, etc.  Note that having holes in a
bigfile isn't a correctness problem: a hole may merely bump you off of
fast-path code.

We have an opportunity to (ab)use the permissions bits and file
modification time bits to store critical metadata bits without
resorting to reading the footer or using file-system-specific features
like extended attributes.

This implementation will probably not require any NIFs, hooray.

This implementation will not require any large amount of Erlang app
RAM for correctness.  We might want the file system's page cache to
keep directory & inode data hot, but that's only just a nice
performance feature.

Another reason for using large files rather than LevelDB's relatively
small files is based on my assumptions about disk technology, past &
present:

* Winchester disks will still be the lowest-cost option for huge (1PB
  and above) storage.
* Winchester disks will continue to slowly improve storage capacity
* Winchester disks will have random access times remain flat.

Those trends will continue to favor storage strategies that emphasize
sequential I/O patterns.  LevelDB's use of 2MB & 4MB files creates
IMHO too much random disk I/O.

It should now be quite clear why we would like Canopy and Riak KV to
collude share assumptions about key naming & storage.  Assume a Riak
KV cluster of 256 machines, n_val = 3, and an S3 client that attempts
to fetch a 32MB file that Canopy subdivides into 1MB chunks.

* In a key-oblivious KV + LevelDB system, the 32 chunks' KV read ops
  can be scattered to over 32*3=96 different Riak nodes.  If it's less
  than 96 different Riak nodes, the nodes that receive more than one
  get request will have to do random disk I/O to fetch the chunks.
* In a key-aware KV + strawman system, the 32 chunks' KV read ops
  would all be hashed to the same preflist, e.g. 3 Riak nodes.  Each
  of those 3 nodes can do sequential disk I/O (including using
  `fadvise(2)` to help the OS use sequential disk I/O).

The total amount of random disk I/O is much, much lower in the case of
key-aware Riak KV.

We've had at least one customer say that they want to use hardware
with 100-300TB of local disk per box.  To allow full-sync replication
to run as quickly as possible, we need to limit the amount of disk I/O
as much as possible, and what remains should be as sequential as
possible.  The strawman doesn't eliminate random I/O in repl's case,
but it can reduce it substantially.  When used with replication
enhancements (still locked in my brain), we ought to be able to have
replication run at multi-Gbit/sec speeds.

For vnode handoffs, we need handoff to run as quickly as possible.
We've seen Voxer's cluster(*) (using eleveldb) not be able to run
handoff faster than 25MByte/sec; typically it's much slower than that,
e.g. 10MByte/sec.  If a node has 100TB of storage in use, and
sysadmins want to remove that node from the cluster, they'll have to
wait 48.5 days at 25MByte/sec, 121 days at 10MByte/sec.  IMHO, we must
be able to have full handoff run at something close to 100MByte/sec
(line rate for 1GBit/sec Ethernet) and preferably much faster.

* I took some detailed disk I/O & DTrace-fueled handoff fold
  measurements during Voxer's recent data migrations.  Dizzy likely
  has additional data to corroborate/refute my summary above.

Anti-entropy mechanism will be mandatory to detect & fix various
errors for objects that are rarely accessed.  This strawman will
greatly reduce the I/O required for any conceivable (IMHO)
anti-entropy mechanism, at least when compared to any current Riak
backend.
