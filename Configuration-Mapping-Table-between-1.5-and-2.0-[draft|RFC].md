Some important configuration changes happened between 1.5 and 2.0, Not only translating items 1:1.

Value following with `=` is its default value.

The file name has changed from `app.config` and `vm.args` to only `riak_cs.conf`, whose path haven't changed.

# Riak CS

### Items effective in the config file in 2.0 by default

Note: `storage.stats.schedule.$time` does not have any default
value but an example is added.

|      1.5                           |        2.0                            |
|:-----------------------------------|:--------------------------------------|
|`{cs_ip, "127.0.0.1"}`              |`listener = 127.0.0.1:8080`            |
|`{cs_port, 8080}`                   |included above                         |
|`{riak_ip, "127.0.0.1"}`            |`riak_host = 127.0.0.1:8087`           |
|`{riak_pb_port, 8087}`              |included above                         |
|`{stanchion_ip, "127.0.0.1"}`       |`stanchion_host = 127.0.0.=:8085`      |
|`{stanchion_port, 8085 }`           |included above                         |
|`{stanchion_ssl, false }`           |`stanchion_ssl = off`                  |
|`{anonymous_user_creation, false}`  |`anonymous_user_creation = off`        |
|`{admin_key, "admin-key"}`          |`admin.key = admin-key`                |
|`{admin_secret, "admin-secret"}`    |`admin.secret = admin-secret`          |
|`{cs_root_host, "s3.amazonaws.com"}`|`root_host = s3.amazonaws.com`         |
|`{connection_pools,[`               |                                       |
|` {request_pool, {128, 0} },`       |`pool.request.size = 128`              |
|                                    |`pool.request.overflow = 0`            |
|` {bucket_list_pool, {5, 0} }`      |`pool.list.size = 5`                   |
|                                    |`pool.list.overflow = 0`               |
|`{trust_x_forwarded_for, false}`    |`trust_x_forwarded_for = off`          |
|`{leeway_seconds, 86400}`           |`gc.leeway_seconds = 24h`              |
|`{gc_interval, 900}`                |`gc.interval = 15m`                    |
|`{gc_retry_interval, 21600}`        |`gc.retry_interval = 6h`               |
|`{access_log_flush_factor, 1}`      |`access.stats.log_flush_factor = 1`    |
|`{access_log_flush_size, 1000000}`  |`access.stats.log_flush_size = 1000000`|
|`{access_archive_period, 3600}`     |`access.stats.archive_period = 1h`     |
|`{access_archiver_max_backlog, 2}`  |`access.stats.archiver_max_backlog = 2`|
|no explicit default                 |`access.stats.archiver_max_workers = 2`|
|`{storage_schedule, []}`            |`storage.stats.schedule.$time = "06:00`|
|`{storage_archive_period, 86400}`   |`storage.stats.archive_period = 1d`    |
|`{usage_request_limit, 744}`        |`storage.stats.request_limit = 31d`    |



### Items hidden or commented out in 2.0 by default

wip

              %% Port and IP address to listen on for system
              %% administration tasks. Uncomment the following lines
              %% to use a separate IP and port for administrative
              %% API calls.
              %% {admin_ip, "127.0.0.1"},
              %% {admin_port, 8000 } ,

              %% If SSL needed, un-comment. Without SSL
              %% section, CS will be accessible via http.
              %% {ssl, [
              %%        {certfile, "./etc/cert.pem"},
              %%        {keyfile, "./etc/key.pem"}
              %%       ]},





              %% == API and Authentication ==
             {rewrite_module, riak_cs_s3_rewrite },
             {auth_module, riak_cs_s3_auth },

              %% == Bucket (List Objects) ==

              %% Set this to false if you're running
              %% Riak nodes prior to version 1.4.0.
              {fold_objects_for_list_keys, true},

              %% == n-val 1 GET requests ==

              {n_val_1_get_requests, true},

              %% == Rolling upgrade support ==

              %% Riak CS version number. This is used to selectively
              %% enable new features for the current version to better
              %% support rolling upgrades. New installs should not
              %% need to modify this. If peforming a rolling upgrade
              %% then keep the original value (if not defined, Riak CS
              %% uses 0 instead) of old app.config until all nodes
              %% have been upgraded and then set to the new value.
              {cs_version, 10300 },

              %% == Usage recording ==

  
              {gc_paginated_indexes, true},
               %% == DTrace ==

              %% If your Erlang virtual machine supports DTrace (or
              %% user-space SystemTap), set dtrace_support to true.
              {dtrace_support, false}

             ]},

 {webmachine, [
               %% custom server name at http response header "Server: Riak CS"
               {server_name, "Riak CS"},

               %% The webmachine_log_handler entry can be
               %% commented-out or removed to disable access
               %% logging. Do not remove the
               %% riak_cs_access_log_handler entry.
               {log_handlers, [
%%                               {webmachine_perf_log_handler, ["./log"]},
                               {webmachine_log_handler, ["./log"]},
                               {riak_cs_access_log_handler, []}
                              ]}
              ]},

 {lager, [
          %% What handlers to install with what arguments
          %% The defaults for the logfiles are to rotate the files when
          %% they reach 10Mb or at midnight, whichever comes first, and keep
          %% the last 5 rotations. See the lager README for a description of
          %% the time rotation format:
          %% https://github.com/basho/lager/blob/master/README.org
          %%
          %% If you wish to disable rotation, you can either set the size to 0
          %% and the rotation time to "", or instead specify a 2-tuple that only
          %% consists of {Logfile, Level}.
          %%
          %% To enable logging to syslog, add the following handler:
          %%
          %% {lager_syslog_backend, ["riak", local1, info]}
          {handlers, [
                      {lager_console_backend, info},
                      {lager_file_backend, [{file, "./log/error.log"},
                                            {level, error},
                                            {size, 10485760}, 



# Stanchion

# Misc

## lager
## vm.args