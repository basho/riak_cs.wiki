Welcome to the Riak CS wiki!

* [[Architecture Overview]]
* [Quickstarting Development](https://github.com/basho/riak_cs/wiki/QuickStart)

This wiki contains information about the workflow and processes used
for Riak CS development. Package downloads and documentation about
installing, configuring, and using Riak CS are available
[here](http://docs.basho.com/riakcs/latest/).

## General
* [[Git Workflow|Git Flow]]
* [[Making-a-Release]]
* [[Package-Downloads]]
* [[Refactoring Guidelines]]

## Internals
* [[Object Chunking and Garbage Collection]]
* [[Buckets-and-Users]]
* [[Manifest Resolution|Manifest Sibling Resolution]]
* [[Active-Deletion-of-Small-Objects]]
* [[Riak-CS-and-Stanchion-metrics]]
* [[Logging-Access-Stats]], [[Logging-Storage-Stats]]
* [[Querying-Access-Stats]], [[Querying-Storage-Stats]]
* [[Native-API]]

## Misc

* [[S3cmd-Configuration]]
* [[Using-s3curl]]
* [[Ricon-2012-Talk]]

## Stale

* [Stanchion README](https://github.com/basho/stanchion/blob/develop/README.org)
* `[RFC]-Riak-CS-and-Stanchion-metrics-2.1`
* [[Riak-Configuration]]
* [[Release-Verification]]
* [[2.0-Testing]]
* [[1.0-Testing-Checklist]]
* [Configuration-Mapping-Table-between-1.5-and-2.0](https://github.com/basho/riak_cs/blob/2.0.0pre1/RELEASE-NOTES.md#configuration-mapping-table-between-15-and-20)
* [[Large-Files]], [[Large-file-fsm-checkpointing]], [[Large-file-process-responsibilities]], [[Garbage-Collection]]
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
