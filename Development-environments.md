[QuickStart docs](http://docs.basho.com/riakcs/latest/tutorials/quick-start-riak-cs/)

## buid Riak EDS
```
git clone git@github.com:basho/riak_ee.git
cd riak_ee
git checkout -b version version
make stage
```

## edit etc/app.config

```
--- app.config.org	2012-10-12 11:35:45.000000000 +0900
+++ app.config	2012-10-12 13:42:43.000000000 +0900
@@ -21,6 +21,7 @@
 
  %% Riak Core config
  {riak_core, [
+              {default_bucket_props, [{allow_mult, true}]},
               %% Default location of ringstate
               {ring_state_dir, "./data/ring"},
 
@@ -73,7 +74,21 @@
  {riak_kv, [
             %% Storage_backend specifies the Erlang module defining the storage
             %% mechanism that will be used on this node.
-            {storage_backend, riak_kv_bitcask_backend},
+            %% {storage_backend, riak_kv_bitcask_backend},
+            {add_paths, ["/usr/local/src/riak_cs/rel/riak-cs/lib/riak_cs/ebin"]}, %% set your riak_cs path.
+            {storage_backend, riak_cs_kv_multi_backend},
+            {multi_backend_prefix_list, [{<<"0b:">>, be_blocks}]},
+            {multi_backend_default, be_default},
+            {multi_backend, [
+                {be_default, riak_kv_eleveldb_backend, [
+                    {max_open_files, 50},
+                    {data_root, "/usr/local/src/riak_ee/rel/riak/data/leveldb"}
+                ]},
+                {be_blocks, riak_kv_bitcask_backend, [
+                    {data_root, "/usr/local/src/riak_ee/rel/riak/data/bitcask"}
+                ]}
+            ]},
+
 
             %% raw_name is the first part of all URLS used by the Riak raw HTTP
             %% interface.  See riak_web.erl and raw_http_resource.erl for
```

## change cs_root_host if you need.

if you use your domain on RiakCS, set your root hostname. `cs_root_host` is used to get bucketname by RiakCS.

```erlang
{cs_root_host,  "riakcs.dev"},
```

In this setting, if HTTP Header contains `Host: bucket1.riakcs.dev`, bucket name is `bucket1`.

## run Riak EDS

```
cd bin
./riak console (or run)
```

## Riak CS

### build
```
git clone git@github.com:basho/riak_cs.git
cd riak_cs
git checkout -b version version
make stage
```

### run

```
cd sbin
riak-cs console (or run)
```

## Stanchion

### build

```
git clone git@github.com:basho/stanchion.git
cd stanchion
git checkout -b version version
make stage
```

### run

```
cd sbin
./stanchion console (or run)
```



## next: [Specified Admin User](http://docs.basho.com/riakcs/latest/cookbooks/configuration/Configuring-Riak-CS/#Specifying-the-Admin-User)