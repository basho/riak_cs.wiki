# Url Mapping for Riak CS 1.3.0 (Proposed)

## Overview

This document is to outline a mapping of S3 API URLs to their
rewritten format that is processed by Webmachine. The reasons for
doing this are thus:

1. I don't like the S3 API.
1. Things like subresources complicate the way we have to organize and
construct our Webmachine resource modules. It makes writing and
maintaining them needlessly complicated.
1. See #1.

## URL Mapping

### Service Operations

* `GET Service`
    * `GET /` -> `GET /buckets`

### Bucket Operations

*Note* Common method to specify bucket is to prefix bucket name to `Host` header value

* `GET Bucket`
    * `GET /` or `GET /<bucket>` -> `GET /buckets/<bucket>/objects`
* `HEAD|PUT|DELETE Bucket` (Common method to specify bucket is to prefix bucket name to `Host` header value)
    * `<VERB> /` or `<VERB> /<bucket>` -> `<VERB> /buckets/<bucket>`
* `GET Bucket acl`
    * `GET /?acl` -> `GET /buckets/<bucket>/acl`
* `PUT Bucket acl`
    * `PUT /?acl` -> `PUT /buckets/<bucket>/acl`
* `GET Bucket location`
    * `GET /?location`-> `GET /buckets/<bucket>/location`
* `PUT Bucket location`
    * `PUT /?location`-> `PUT /buckets/<bucket>/location`
* `GET Bucket versioning`
    * `GET /?versioning`-> `GET /buckets/<bucket>/versioning`
* `PUT Bucket versioning`
    * `PUT /?versioning`-> `PUT /buckets/<bucket>/versioning`

*TODO*  Add multipart mappings and the rest of the subresources

### Object Operations

*Note* Common method to specify bucket is to prefix bucket name to `Host` header value

* `GET Object`
    * `GET /<object>` -> `GET /buckets/<bucket>/objects/<object>`
* `PUT Object`
    * `PUT /<object>` -> `PUT /buckets/<bucket>/objects/<object>`
* `GET Object acl`
    * `GET /<object>?acl` -> `GET /buckets/<bucket>/objects/<object>/acl`
* `PUT Object acl`
    * `PUT /<object>` -> `PUT /buckets/<bucket>/objects/<object>/acl`

*TODO*  Add multipart mappings
