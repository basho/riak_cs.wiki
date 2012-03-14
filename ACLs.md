# Access Control Lists

Access Control Lists (ACL) are a means to grant and deny access to buckets and objects. Each bucket and object will have an ACL associated with it. A default ACL is created when a bucket or object is created that grants full control to the creating party and denies access to all other parties. The MOSS ACLs are modeled after S3 ACLs. More information on S3 ACLs can be found [here](http://docs.amazonwebservices.com/AmazonS3/latest/dev/ACLOverview.html).

## Prerequisites

#### Serialization of Bucket Requests
Bucket names *must* be globally unique. To avoid conflicts all bucket creation requests are made to an instance of the [*stanchion*](https://github.com/basho/stanchion) application. It is up to the *stanchion* application to ensure that the bucket creation is serialized and the specific details are outside the scope of this document. 

#### Admin User
An admin user is needed to properly sign requests from MOSS to the *stanchion* as a means to avoid unauthorized users from creating buckets or tampering with bucket ownership or access information. This can be handled via entries in the *app.config* file. 

#### Changes to structure of User Accounts
The original user account representation had the following fields: *name*, *key_id*, *key_secret*, *buckets*.
 The updated account representation has the following fields: *email*, *name*, *display_name*, *key_id*, *key_secret*, *canonical_id*. The *email* address must be globally unique and the *display_name* is just the user portion of the email address.

The bucket ownership information is now stored in the `<<moss.buckets>>` bucket. Each key in the `<<moss.buckets>>` bucket is the name of a bucket and the value is the *key_id* of the owner. Applications needing bucket ownership information can query this bucket instead of relying on lists of buckets stored with each individual user account.

#### Changes to the processing of User Accounts
Support for *PUT* requests needs to be added to the *users* resource so that existing user account can be modified. This will allow original user account representations to be updated with the new required fields. 

User email addresses must be globally unique. To avoid conflicts all user creation and modification requests are made to an instance of the [*stanchion*](https://github.com/basho/stanchion) application. It is up to the *stanchion* application to ensure that the user request is serialized and the specific details are outside the scope of this document. 

## Representations

XML is the only supported external format for ACLs. In the future other formats such as [JSON](http://www.json.org) may be supported.

Internally the ACLs are represented as Erlang records. This is more space efficient and facilitates access to the ACL data while processing requests. 

* Example XML representation of an ACL
```
<?xml version="1.0" encoding="UTF-8"?>
<AccessControlPolicy xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
  <Owner>
    <ID>abcd123</ID>
    <DisplayName>joebob</DisplayName>
  </Owner>
  <AccessControlList>
    <Grant>
      <Grantee xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:type="Canonical User">
        <ID>abcd123</ID>
        <DisplayName>joebob</DisplayName>
      </Grantee>
      <Permission>FULL_CONTROL</Permission>
    </Grant>
  </AccessControlList>
</AccessControlPolicy>
```

* Erlang record structure for an ACL
```
-record(acl_v1, {owner :: {string(), string()},
                 grants :: [acl_grant()]}).

-type acl_grant() :: {{string(), string()}, acl_perms()}.
-type acl_perms() :: [acl_perm()].
-type acl_perm() :: 'READ' | 'WRITE' | 'READ_ACP' | 'WRITE_ACP' | 'FULL_CONTROL'.
```

* Example Erlang representation of an ACL
```
{acl_v1,{"joebob","abcd123"},                                          
        [{{"joebob","abcd123"},['FULL_CONTROL']}]}
```

## Permissions
#### Bucket Permissions
  * *READ* - Grantee may list the objects in the bucket
  * *READ_ACP* - Grantee may read the bucket ACL
  * *WRITE* - Grantee may create, overwrite, and delete any object in the bucket
  * *WRITE_ACP* - Grantee may write the ACL for the applicable bucket
  * *FULL_CONTROL* - Grantee has *READ*, *WRITE*, *READ_ACP*, and *WRITE_ACP* permissions on the bucket

#### Object Permissions
  * *READ* - Grantee may read the object data and its metadata
  * *READ_ACP* - Grantee may read the object ACL. *Note:* The object owner may read the object ACL even if not explicitly granted *READ_ACP* permission.
  * *WRITE_ACP* - Grantee may write the ACL for the applicable object. *Note:* The object owner may write the object ACL even if not explicitly granted *WRITE_ACP* permission.
  * *FULL_CONTROL* - Grantee has *READ*, *READ_ACP*, and *WRITE_ACP* permissions on the object

## Buckets
The bucket ACL is stored as object metadata for a bucket ownership object in the `<<moss.buckets>>` bucket. This bucket should only be written by the *stanchion* application; therefore, all requests for modification of a bucket ACL *should be* serialized through *stanchion*. While this will cause undesirable serialization of these requests, I believe it is appropriate based on the following statement from [this](http://docs.amazonwebservices.com/AmazonS3/2006-03-01/dev/BucketRestrictions.html) information from Amazon regarding restrictions on bucket operations:

  > Because bucket operations work against a centralized, global resource space, it is not appropriate to make bucket create or delete calls on the high availability code path of your application.

This statement only directly references create or delete calls, but I have taken a more broad interpretation to include requests that modify the ACL.

## Objects
The object ACL is stored with each object as a metadata field. If no ACL information is present in the object creation request a default ACL is created granting the creator both ownership and full access control and denying access to all other parties. Object ACLs need to be able to deal with sibling conflict resolution. 