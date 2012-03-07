## 1.0
* ACLs
  * Objects ACLs (*Kelly*)
  * Support non-default ACL at bucket creation time (`x-amz-acl` header) (*Kelly*)
* Usage and billing (*Brian*)
* Sibling resolution
  * Completion and merging of get and put fsm changes including resolution code. (*Reid*, *Kelly*)
  * Changes to delete fsm (*Reid* or *Kelly*)
  * Finish updates for fsm tests (*Reid*, *Kelly*)
* Make adjustments so bucket and key names are more concise (*Scott* and/or *Reid*)
* Updates to fs backend for async folding, etc. (*Scott*)
* Document multi-backend setup and communicate to Bonnie for inclusion in official docs (*Scott*)
* Add verbose/debugging option to MOSS FSMs to return additional
  info. E.g. underlying UUID, # failures to write chunks, PB reconnect
  count. *Is adding lager statements at debug level and using
  `lager:set_loglevel` sufficient?*
* More graceful handling of `moss -> riak` connection failures
* Increase block size default to 4MB? There is an outstanding pr to make
  the max content length configurable via the app.config. Perhaps that is sufficient
  for now?
* Automate release verification script. Include any useful regression scripts from prs as appropriate
* Testing (*All*)

## Immediately post-1.0
* Small file optimization (for objects < block size)
* Repl - TODO: add page with Scott's ideas and link to it here. *Can this wait post-1.0? What are SoftBank's expectations?*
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
* Investigate and decide on a more long-term solution for request serialization for things requiring global namespacing
* Expand s3 api support.
* Much, much more...
