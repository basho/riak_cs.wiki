To create a user account you simply need to provide a username and do an HTTP POST. Here's an example:

    curl -X POST -d name=foobar http://localhost:8080/user

The response will be JSON and look something like:

```
{
    "buckets": [], 
    "key_id": "324ABC0713CD0B420EFC086821BFAE7ED81442C", 
    "key_secret": "5BE84D7EEA1AEEAACF070A1982DDA74DA0AA5DA7", 
    "name": "foobar"
}
```

The `key_id` and `key_secret` can then be used for authenticating requests with MOSS.
Use them for the following values in your `~/.s3cmd` configuration file:

* JSON `key_id` -> `~/.s3cmd` `access_key` field
* JSON `key_secret` -> `~/.s3cmd` `secret_key` field