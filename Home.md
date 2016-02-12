Welcome to the Riak CS wiki!

This wiki contains information about the workflow and processes used
for Riak CS development. Package downloads and documentation about
installing, configuring, and using Riak CS are available
[here](http://docs.basho.com/riakcs/latest/).

## General
* [[Git Workflow|Git Flow]]

## Internals
* [[Object Chunking and Garbage Collection]]
* [[Manifest Resolution|Manifest Sibling Resolution]]
* [[Refactoring Guidelines]]

## Testing

See `riak_test/README.md` in the code tree.

## Stale

* [[EC2 Performance Testing Quickstart]]
* [[1.4 Testing]]: most of tests written here is included in automated
  integration test (aka `riak_test`), except 5TB object upload test.
* [[DTrace Scripts]]: dev team has been bad maintaining probes in CS
* [[Automated performance testing]]: currently the team is not using
  this performance testing.
* [[Migrating from other Providers|Cloud Migration]]
* [[Running the automated tests]] is not all-valid anymore, as all
  these tests are integrated as `riak_test`.
* [[Running the ceph s3-tests|Running-Ceph-S3-Tests]] still valid, but
  this is fully automated in `riak_test`. For latest state,
  `client_tests/python/ceph_tests` in the code tree.
* [[Refactorings]]
* [[Code repository reorganization]]

## All pages

[[1.0-Testing-Checklist]]
[[2.0-Testing]]
[[Active-Deletion-of-Small-Objects]]
[[Configuration-Mapping-Table-between-1.5-and-2.0-[RFC]]]
[[Garbage-Collection]]
[[Large-Files]]
[[Large-file-fsm-checkpointing]]
[[Large-file-process-responsibilities]]
[[Logging-Access-Stats]]
[[Logging-Storage-Stats]]
[[Making-a-Release]]
[[Native-API]]
[[Package-Downloads]]
[[Querying-Access-Stats]]
[[Querying-Storage-Stats]]
[[Release-Verification]]
[[Replication-Internals]]
[[Riak-Configuration]]
[[Ricon-2012-Talk]]
[[S3cmd-Configuration]]
[[Using-s3curl]]
[[ [RFC]-Riak-CS-and-Stanchion-metrics-2.1 ]]
