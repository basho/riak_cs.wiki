# Riak CS Roadmap

## 1.4 (Tenative release target: June)
    -OpenStack Integration
        - Authentication module for Keystone authentication service
        - Support for OpenStack Object Storage API (v1)
    - Further improvements to performance and stability of listing the
      contents of large buckets
    - Full support for behavior described by S3 Object Copy API operation
    - Internal software reorganization to improve agility, reduce
      maintenance costs, and provide the ability to use the system in
      different modes of operation or reuse certain subsystems for
      other purposes.
    - Add ability to modify the user name and email address associated
      with an Riak CS user account.
    - Add support for all bucket policy principals and conditions.

## 1.5 (Tenative release Target: September)
    - Object versioning support.
    - Need to reexamine the storage backend solution and provide
      alternative for bitcask. The fs2 backend needs another look and
      probably some more work or we may need to go back to the drawing
      board.

## 1.6 (Tenative release Target: Late 2013/Early 2014)
    - API expansion. POST support for storing objects, ability to delete
      multiple objects in a single request, and website hosting support
      similar to S3 are candidates. Object versioning leads the list if it
      did not get done for 1.4.
    - Make any changes required to take advantage of Riak work for
      selective bucket replication policy. This includes extension to
      bucket policy language to allow replication policy to be specified.
    - Options for compression of data.
    - Server-side encryption of object data.
    - User data modeling improvements. Support for accounts that encompass
      multiple users. Improve data model to avoid index queries in favor
      of direct lookups where possible.
    - Cloudstack integration work (if needed).
    - Implement at least one additional mode of requested authentication.

## Beyond 2013
    - Stanchion as it exists must change. If Riak strong consistency
      support is ready it is the ideal choice, but we cannot wait for it
      indefinitely. If it is not ready then implement another solution.
    - Exploratory work: Investigate an erasure coding system different
      from existing Riak KV that may be used to underpin
      CS. Prototype-level work only.
    - Investigate adding search or query capability for Riak CS data.

## Ongoing Work Spanning Releases
    - Continue to expand S3 API support.
    - Continue to improve S3 API compliance.
    - Continue to measure and improve performance relative to competitors.
    - Explore integration options and opportunities.
