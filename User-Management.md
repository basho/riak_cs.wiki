## Creating a user

*NOTE:* As of Riak CS 1.1, you will have to set
`{anonymous_user_creation, true}` in the Riak CS app.config, if you
want to be able to create user without authenticating yourself. By
default, only the admin user may create new user accounts.

To create a user account you simply need to provide a unique email
address and a username and do an HTTP PUT or POST. Here's an example:

    curl -H 'Content-Type: application/json' -X POST http://localhost:8080/riak-cs/user --data '{"email":"foobar@foobar.com", "name":"foo bar"}'

The submitted user document may be either JSON or XML, but the type
should match the value of the `Content-Type` header used. Examples for
JSON and XML follow:

JSON
```
{
  "email" : "foobar@foobar.com",
  "name" : "foo bar"
}
```

XML
```
<User>
  <Email>foobar@foobar.com</Email>
  <Name>foo bar</Name>
</User>
```

The response may be JSON or XML and look something like:

JSON
```
{
    "Email": "joe@bob.com",
    "DisplayName": "foobar"
    "KeyId": "324ABC0713CD0B420EFC086821BFAE7ED81442C",
    "KeySecret": "5BE84D7EEA1AEEAACF070A1982DDA74DA0AA5DA7",
    "Name": "foo bar",
    "Id":"8d6f05190095117120d4449484f5d87691aa03801cc4914411ab432e6ee0fd6b",
    "Buckets": []
}
```

XML
```
<User>
  <Email>joe@bob.com</Email>
  <DisplayName>foobar</DisplayName>
  <KeyId>324ABC0713CD0B420EFC086821BFAE7ED81442C</KeyId>
  <KeySecret>5BE84D7EEA1AEEAACF070A1982DDA74DA0AA5DA7</KeySecret>
  <Name>foo bar</Name>
  <Id>8d6f05190095117120d4449484f5d87691aa03801cc4914411ab432e6ee0fd6b</Id>
  <Buckets></Buckets>
</User>
```

The `KeyId` and `KeySecret` can then be used for authenticating requests with MOSS.
Use them for the following values in your `~/.s3cmd` configuration file:

* JSON `KeyId` -> `~/.s3cmd` `access_key` field
* JSON `KeySecret` -> `~/.s3cmd` `secret_key` field

The canonical id represented by the `id` field is used as an alternative to email address
as a method of user identification when granting or revoking ACL permissions.

* JSON `Id` -> `USER_CANONICAL_ID` for use with `--acl-grant` or `--acl-revoke` options

## Designating an admin user

Once a user has been created, you should designate a user as an admin
by editing the replacing the `admin_key` and `admin_secret` in
`etc/app.config` with the users credentials.  Once done, do not forget
to update the same credentials in `stanchion`. This is a powerful role
and gives the designee an administrative capabilities within the
system.  As such caution should be used to protect the access
credentials of the admin user.

## Retrieving a user's account information

A user may retrieve their account information by sending a properly
signed request to the `riak-cs/user` resource. Additionally, the admin
user may request the information for any individual user on the system
as part of their role as administrator.  Users are only permitted to
retrieve information for their account.

Assuming the proper credentials were set in the `.s3cfg` file, an
s3cmd request to retrieve this information would look like this:

```
s3cmd get s3://riak-cs/user -
```

Using the admin credentials to retrieve another user's info would look
like this:

```
s3cmd -c ~./s3cfg-admin get s3://riak-cs/user/XQKMYF4UL_MMTDFD6NCN
```

In this example, `XQKMYF4UL_MMTDFD6NCN` is the `key_id` of the user
whose information the administrator wishes to retrieve.

## Retrieving a list of all users

The admin user may retrieve a list of all user accounts on the
system. This accomplished via a properly signed HTTP GET request to
the `riak-cs/users` resource. Any non-admin user request for the user
list is rejected and a `403 Forbidden` error is returned. This request
does not properly work with `s3cmd`, but can be performed using a less
dogmatic tool such as `s3-curl`. A sample URL for a user listing request
would look like this:


```
GET http://data.mystorage.me/riak-cs/users -
```

An example using `s3-curl` that assumes properly specified credentials for
the admin user in the `.s3curl` configuration file with an id of
`admin` is as follows:

```
s3curl --id admin -- http://data.mystorage.me/riak-cs/users
```

By default the listing of all users includes accounts that are both
*enabled* and *disabled*. The list can be filtered to only include
*enabled* or *disabled* accounts by using the `status` query parameter
with a value of `enabled` or `disabled` respectively.

## Enabling and disabling a user account

A user may use a `PUT` to `/riak-cs/user` to disabled their
account. The put must include a document with a `status` field whose
value is *disabled*. JSON or XML formats are supported for this
document. Samples of each are shown below. The `Content-Type` header
should also be set appropriately. The admin user may also disable or
reenable a user's account via a `PUT` to
`/riak-cs/user/<user-key-id>`. Users may not reenable their own
account once it is disabled.

### Sample JSON status update document
```
{
  "status" : "enabled"
}
```

### Sample XML status update document
```
<?xml version="1.0" encoding="UTF-8"?>
<UserUpdate>
<Status>disabled</Status>
</UserUpdate>
```

## Issuing new user credentials
The `key_secret` for a user account can be reissued by a `PUT` to
`/riak-cs/user` with the appropriate JSON or XML document. For admin
users the `PUT` would be to `/riak-cs/user/<key-id>`. The documents
should look as follows:

### JSON
```
{"new_key_secret":true}
```

### XML
```
<?xml version="1.0" encoding="UTF-8"?>
<UserUpdate>
  <NewKeySecret>true</NewKeySecret>
</UserUpdate>
```

*NOTE:* The `new_key_secret` field may be combined with other user
 update fields in the same request. Currently, the only other
 supported field is `status`, but more may be added in the
 future. Unsupported fields are simply ignored.
