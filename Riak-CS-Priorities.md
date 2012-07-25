## *esca quod ignes furor*
### 1.2
* MDC replication support (*already in progress*)
* Filesystem backend - part deux (*Scott*)
* Transition all remaining `riak_moss` references to `riak_cs`.
* Major code refactoring and cleanup
  * Improve code readability and cleanliness
  * Break out modules that are shared by `riak_cs` and `stanchion`.
  * Decouple the S3 API and authentication schemes so that other APIs or authentication schemes can be more easily supported. (major OAuth support feature request from AT&T). 
* Implement a more robust solution for request serialization for things requiring global namespacing (HA serialization) 
* Single-range queries (as supported by S3)
* Multi-part uploads and support for file uploads up to 5TB (parity with S3) 
* Paged results from listing all objects in a bucket
* Continue to expand automated testing
  * harness tests
  * more `eqc` tests
  * expand suite of client tests

### 1.3 and beyond
* OpenStack integration
* Search capability
* Improve multi-tenancy
* Object versioning
* Object encryption

### Related Tasks
* Determine if the branch of `webmachine` being used by Riak CS (`wrd-content-length-with-streaming`) could be made suitable to be merged into the mainline