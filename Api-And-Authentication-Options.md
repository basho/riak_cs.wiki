This document dicusses the different API and authentication options
available for use with Riak CS. Other options may be added in the
future and user input on this is welcome.

## APIs

Riak CS can present different APIs by using the URL rewriting
capabilities of Webmachine. Configuring what API Riak CS uses is done
by specifying the proper *rewrite* module in the configuration file. A
rewrite module contains a set of rules for translating requests made
using a particular API to requests in the native Riak CS API. The
native API was designed to facilitate the organization and maintenance
of the Riak CS Webmachine resource modules.

* S3 API
    * Module: `riak_cs_s3_rewrite`
    * [Documentation](http://docs.aws.amazon.com/AmazonS3/latest/API/APIRest.html)
    * [[Mapping|Mapping-From-S3-API-to-Riak-CS-internal-API]]
* OOS API v1
    * Module: `riak_cs_oos_rewrite`
    * [Documentation](http://docs.openstack.org/api/openstack-object-storage/1.0/content/index.html)
    * [[Mapping|Mapping-From-OOS-API-to-Riak-CS-internal-API]]
* Riak CS Native API *a.k.a.* what you get if you decline to choose an API
    * [[Documentation|Native-API]]

Selecting an API is done by adding or changing the `rewrite_module`
key in the Riak CS `app.config` file. *e.g.* To instruct Riak CS to
present the S3 API, ensure the following is contained in the
`app.config` in the `riak_cs` section:

```
{rewrite_module, riak_cs_s3_rewrite}
```

The S3 API is the default that is set in the configuration that is
included when installing a Riak CS package or building from source.

## Authentication Options
* S3 Signature Authentication
    * Module name: `riak_cs_s3_auth`
    * [Documentation](http://docs.aws.amazon.com/AmazonS3/latest/dev/BucketRestrictions.html)
* Keystone Authentication
    * Module name: `riak-cs_keystone_auth`
    * [Documentation](http://docs.openstack.org/api/openstack-identity-service/2.0/content/index.html)
* S3 Passthru Authentication
    * Module name: `riak_cs_s3_passthru_auth`
    * This module requires a valid user `key_id` to be included in the
      `Authorization` header value, but no signature is
      required. *e.g.* A valid header using this authentication module
      would look like this: `Authorization: AWS
      4REM9H9ZKMXW-DZDC8RV`. **Warning:** This module is only intended
      for use in development or testing scenarios.
* No Authentication
    * This mode is enabled if no authentication module is
    specified. This option mode may be useful for testing or for
    storing and retrieving large objects in Riak without the concept
    of bucket or object ownership. There is no privacy or access
    control enforcement using this mode of operation. All bucket and
    objects are created under a single anonymous account and may be
    accessed or modified by any usesr of the syste. **Warning** There
    is **no means** to to from this mode of operation to an
    authenticated mode of operation and expect data to be
    automatically migrated an protected by a subsequently created user
    account.
