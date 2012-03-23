## 1.0
* Manifest changes: (late edit by SLF 08 March 2012): (*Scott*)
  * Add cluster-id member to manifest record **Merged**
  * Add proplist() member to manifest record, to allow greater flexibility for not-present-in-every-record
    data as well as for additions to the record where we don't yet want to change the size of the record. **Merged**
  * Migration/conversion func for AT&T and anybody else (*Scott*) *This may become unnecessary if AT&T does let us start from scratch. Will have to check with Tony for more on this.*
* Data structure version numbering review (*Scott*) **Done**
* gen_server & related call timeout review: use `infinity` for all 100% intra-VM calls (*Scott*)
* ACLs
  * Objects ACLs (*Kelly*) **Merged**
  * Support non-default ACL at bucket creation time (`x-amz-acl` header) (*Kelly*) **Merged**
* Usage and billing (*Bryan*) **In Review**
* Sibling resolution
  * Completion and merging of get and put fsm changes including resolution code. (*Reid*, *Kelly*) **Merged**
  * Changes to delete fsm (*Reid* or *Kelly*) **Merged**
  * Finish updates for fsm tests (*Reid*, *Kelly*) **Merged**
* Make adjustments so bucket and key names are more concise (*Scott* and/or *Reid*) **Merged**
  * S3 bucket -> fixed length ID assignment by Stanchion? (SLF: Kelly, please confirm) (Kelly: Yes)
  * Migration/conversion process for AT&T and anybody else (*Scott* and/or DAs?) *This may become unnecessary if AT&T does let us start from scratch. Will have to check with Tony for more on this.*
* Updates to fs backend for async folding, etc. (*Scott*) **Done**
* Document multi-backend setup and communicate to Bonnie for inclusion in official docs (*Scott*) 
* Add verbose/debugging option to MOSS FSMs to return additional
  info. E.g. underlying UUID, # failures to write chunks, PB reconnect
  count. *Is adding lager statements at debug level and using
  `lager:set_loglevel` sufficient?* **Started**
* More graceful handling of `moss -> riak` connection failures 
* Automate release verification script. Include any useful regression scripts from prs as appropriate **Started**
* Testing (*All*)

## Immediately post-1.0
* Small file optimization (for objects < block size)
  * SLF: Kelly, if Bitcask should be viable option for 1.0, then this is a very desirable 1.0 feature.
  * Kelly: I'm game if we have time, but it remains to be seen if that will be the case.
* Repl - TODO: add page with Scott's ideas and link to it here. 
  * SLF: Customer expectations for Repl and 1.0/immediately-post-1.0 are (as best we know) zero.
  My questions this week about cheap but generally useful Repl enhancements have been been only
  for insurance against changing customer whims/demands.
* GC for failed or canceled uploads
* Key listing performance improvments using m/r
* Some change to stanchion to relieve the risk of it as a spof
* Single-range queries (as supported by S3)
* More tests and testing
* Continue research into backend configurations, hashing functions,
  and file data locality (also determine places where we need to
  sync-up with riak development or push for features).
* Connection pooling (this may be added to riak erlang client by clients team)
* Further refine handling of `moss -> riak` connection failures

## Medium to long term post-1.0
* Even more testing.
* Decouple from the s3 api and authentication schemes so we are not permanently bound in that regard
* Break out modules of code used by `riak_cs` and `stanchion` into something like `riak_cs_core`.
* Investigate and decide on a more long-term solution for request serialization for things requiring global namespacing
* Expand s3 api support.
* Other authentication options OOTB
* Encryption support
* Much, much more...
* Look into compression