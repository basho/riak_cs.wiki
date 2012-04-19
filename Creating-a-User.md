To create a user account you simply need to provide a username and do an HTTP POST. Here's an example:

    curl -X POST http://localhost:8080/user --data "email=foobar@foobar.com&name=foo%20bar"

The response will be JSON and look something like:

```
{
    "email": "joe@bob.com",
    "display_name": "foobar"
    "key_id": "324ABC0713CD0B420EFC086821BFAE7ED81442C",
    "key_secret": "5BE84D7EEA1AEEAACF070A1982DDA74DA0AA5DA7",
    "name": "foo bar",
    "id":"8d6f05190095117120d4449484f5d87691aa03801cc4914411ab432e6ee0fd6b",
    "buckets": []
}
```

The `key_id` and `key_secret` can then be used for authenticating requests with Riak CS.
Use them for the following values in your `~/.s3cmd` configuration file:

* JSON `key_id` -> `~/.s3cmd` `access_key` field
* JSON `key_secret` -> `~/.s3cmd` `secret_key` field

The canonical id represented by the `id` field is used as an alternative to email address
as a method of user identification when granting or revoking ACL permissions.

* JSON `id` -> `USER_CANONICAL_ID` for use with `--acl-grant` or `--acl-revoke` options

## Making an existing user into an admin

Once a user has been created, you can configure that user as an admin by editing the replacing the ```admin_key``` and ```admin_secret``` in ```etc/app.config``` with the users credentials.  Once done, do not forget to update the same credentials in ```stanchion```.
