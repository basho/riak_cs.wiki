# Globally Unique Entities

There two entities that must be globally unique within a Riak CS system.

The first entity is *user ids*. Riak CS mandates that each user create an
account using an email address as an identifier and takes steps to
ensure that an email address has not already been used before
accepting a user creation request.

The other entity is *bucket names*. Bucket names must unique within a
Riak CS system and attempts to create a bucket with a name that is
already in use are rejected.

The uniqueness of these entities is enforced by serializing creation
or modification requests involving them. The request serialization
application for the Riak CS system is
[*Stanchion*](https://github.com/basho/stanchion). More specific
details on its implementation can be found in its
[README](https://github.com/basho/stanchion/blob/master/README.org)
file. One result of this forced serialization is that user creation
requests and bucket creation or modification (*i.e.* deletion)
requests are not highly available like other Riak CS system
operations. If the Stanchion application is unavailable or cannot be
reach for any reason then the aforementioned user and bucket
operations will not be allowed to complete. As such, the use of these
operations should be used as preparation for a workflow and not
actually included as part of a workflow.
