This document dicusses how to configure Riak CS to work with the
OpenStack Keystone authentication service.

Riak CS can be configured to use either the OpenStack Object Storage
API or the S3 API in conjunction with using Keystone for
authentication.

## Terminology

The first thing to do is to explain some Keystone terminology. There
are three Keystone entities worth explaining: `tenants`, `users`, and
`roles`.

* `tenant` - A tenant is a collection entity that can contain a number of users
* `user` - A user represents an individual that uses the OpenStack system
* `role` - A role is used to define a link between a user and a tenant
  and indicate permissions of the user within that tenant

The OpenStack `tenant_id` maps to a `key_id` to identify a user
account in Riak CS. In OpenStack only users who are assigned an
*operator* role for a tenant may perform any operations. Other users
that belong to a tenant may be granted access using ACLs.

Currently Riak CS does not support OpenStack ACLs and only permits
access to the tenant operators. ACLs will be supported at a later
time.

By default Riak CS recognizes *admin* and *swiftoperator* as valid
operator roles, but that list can be configured.

Riak CS does not currently support use of multiple authentication
servers via *reseller prefixes*, but if this turns out to be important
based on user feedback, support may be added in the future.

## Configuration

#### API

Set the API using the `rewrite_module` configuration option. To use the S3 API use the following:

```
{rewrite_module, riak_cs_s3_rewrite}
```

To use the OpenStack object storage API:

```
{rewrite_module, riak_cs_oos_rewrite}
```

#### Authentication module

Set the authentication module to specify the Keystone authentication module:

```
{auth_module, riak_cs_keystone_auth}
```

####  Operator roles

Optionally override the default list of valid operator roles. The
default roles are `admin` and `swiftoperator`.

```
{os_operator_roles,  [<<"admin">>, <<"swiftoperator">>, <<"cinnamon">>]}
```

*Note* Each role should be formatted as shown above with two angle
 brackets preceding and following each role value.

#### Root host
catalog.RegionOne.object_store.publicURL = http://swiftproxy:8080/v1/AUTH_$(tenant_id)s
catalog.RegionOne.object_store.adminURL = http://swiftproxy:8080/
catalog.RegionOne.object_store.internalURL = http://swiftproxy:8080/v1/AUTH_$(tenant_id)s
#### Admin token
-define(DEFAULT_OS_ADMIN_TOKEN, "ADMIN").
#### Auth URL
-define(DEFAULT_OS_AUTH_URL, "http://localhost:5000/v2.0/").
#### Tokens Resource
-define(DEFAULT_TOKENS_RESOURCE, "tokens/").

#### S3 Tokens Resource
-define(DEFAULT_S3_TOKENS_RESOURCE, "s3tokens/").
#### Users Resource
-define(DEFAULT_OS_USERS_RESOURCE, "users/").
