## Access Control Lists

Access Control Lists (ACL) are a means to grant and deny access to buckets and objects. Each bucket and object will have an ACL associated with it. A default ACL is created when a bucket or object is created that grants full control to the creating party and denies access to all other parties. The MOSS ACLs are modeled after S3 ACLs. More information on S3 ACLs can be found [here](http://docs.amazonwebservices.com/AmazonS3/latest/dev/ACLOverview.html).

### Representations

Initially XML will be the only support external format for the ACLs. In the future other formats such as [JSON](http://www.json.org) may be supported.

Internally the ACLs will be represented as an Erlang record. This will be more space efficient and facilitate access to the ACL data while processing requests. 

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
                 grantees :: [acl_grantee()]}).
```

* Example Erlang representation of an ACL
```
{acl_v1,{"joebob","abcd123"},                                          
        [{{"joebob","abcd123"},['FULL_CONTROL']}]}
```

### Prerequisites

### Permissions

### Buckets

### Objects