Developer docs;

**Summary**: Since 2.1, Riak CS has introduced a new metric system to monitor the system in much better way and to diagnose system issues. Stanchion has also introduced a metric system that is analogous to that of Riak CS, including `stanchion-admin` command and `/stats` HTTP endpoint.

**Status of this document**: Requesting for comments. Although most implementation has been finished, it is still easy to add/remove items to cover minor improvements that reflect real need from operation viewpoint. As well as changing item names for comprehensive English would be appreciated.

The new metric system has more items than previous system to see

- Statistics of API requests - count, latency, success and errors
- Statistics of Riak PB API performance - count, latency, success and errors
- Statistics of accessing Stanchion
- Waiting time and service time of Stanchion serialization queue
- System metrics like OTP, memory, and
- Mochiweb metrics.

This document will describe basic ideas of new metric system and try to help maintain Riak CS and Stanchion 2.1 system.

## Usage and What's new

Interface to retrive stats information from Riak CS has been command `riak-cs-admin status` and HTTP/JSON API `/riak-cs/stats`, which is not changed. But a lot of new detailed items were added as well as system metrics. See example results of [ `riak-cs-admin status` ](https://gist.github.com/kuenishi/7e3fdd813484bcec5e0b#file-riak-cs-admin-stats-txt) and [ HTTP/JSON API `/riak-cs/stats` ](https://gist.github.com/kuenishi/7e3fdd813484bcec5e0b#file-riak-cs-stats-json).

To Stanchion a new corresponding command and HTTP/JSON API endpoint have been added. They have same granularity of items as that of Riak CS. See example results of [ `stanchion-admin status` ](https://gist.github.com/kuenishi/7e3fdd813484bcec5e0b#file-stanchion-admin-status-txt) and [ HTTP/JSON API `/stats` ](https://gist.github.com/kuenishi/7e3fdd813484bcec5e0b#file-stanchion-stats-json) .

## Terminology and categories 

* in, out - these are for each API call, metrics taken when a request has started and when a request has finished.
* error - if a term 'error' is in metric item name, it stands that the request has failed. Successful requests are for corresponding item that does not include 'error'. Note that most irregular responses with code 50x are not being counted neither.
* one, total - 'one' stands for a time window that is decided by exometer; while 'total' stands for accumulated value since a node has started.
* time - stats for latency from when a request has started and has finished.

Note some may be spill out

- S3 API stats - items staring with prefix `service`, `bucket`, `list`, `multiple_delete`, `object` and `multipart` (names for S3 APIs) are stats for those APIs, typically followed by a term like `put`, `get` or `delete`.
- Stanchion access stats - items starting with prefix `velvet` stand for latency and counts accusing Stanchion process for creating/updating/deleting buckets or creating users. They are useful to know major latency of slow requests are in Stanchion or not.
- riakc - items starting with prefix `riakc` stand for latency and call counts to Riak PB API. `riakc` usually followed by operations like `put` or `get` and their targets like `manifests` or `blocks`. They are also useful to know where major latency comes from, like getting user record, bucket record, or updating manifests and so on.

## Riak CS

As there are > 1000 items, this section is for describing major prefixes.

- service_get
- bucket_put
- bucket_head
- bucket_delete
- bucket_acl_get
- bucket_acl_put
- bucket_policy_get
- bucket_policy_put
- bucket_policy_delete
- bucket_location
- bucket_lifecycle
- bucket_versioning
- list_uploads
- multiple_delete
- list_objects
- object_get
- object_put
- object_put_copy
- object_head
- object_delete
- object_acl
- multipart_post
- multipart_upload_put
- multipart_upload_post
- multipart_upload_delete
- multipart_upload_get
- velvet_creat_user
- velvet_update_user
- velvet_create_bucket
- velvet_delete_bucket
- velvet_set_bucket_acl
- velvet_set_bucket_policy
- velvet_delete_bucket_policy

- riakc_ping
- riakc_get_cs_bucket
- riakc_get_cs_user_strong
- riakc_get_cs_user
- riakc_put_cs_user
- riakc_get_manifest
- riakc_put_manifest
- riakc_delete_manifest
- riakc_get_block_n_one
- riakc_get_block_n_all
- riakc_get_block_remote
- riakc_get_block_legacy
- riakc_put_block
- riakc_put_block_resolved
- riakc_head_block
- riakc_delete_block_constrained
- riakc_delete_block_secondary
- riakc_gc_get_manifest_set
- riakc_gc_put_manifest_set
- riakc_gc_dleete_manifest_set
- riakc_(get|put)_access
- riakc_(get|put)_storage
- riakc_fold_manifest_objs
- riakc_mapred_storage
- riakc_list_all_user_keys
- riakc_list_all_manifest_keys
- riakc_list_users_receive_chunk
- riakc_get_uploads_by_index
- riakc_get_user_by_index
- riakc_get_gc_keys_by_index
- riakc_get_cs_buckets_by_index
- riakc_get_clusterid
- manifest_siblings_bp_sleep
- *_pool_*
- object_web_active_sockets : 0
- object_web_waiting_acceptors : 16
- object_web_port : 8080
- memory_*
- nodename
- connected_nodes
- sys_*

## Stanchion

bucket_create_one : 0
bucket_create_total : 0
bucket_create_time_mean : 0
bucket_create_time_median : 0
bucket_create_time_95 : 0
bucket_create_time_99 : 0
bucket_create_time_100 : 0
bucket_delete_one : 0
bucket_delete_total : 0
bucket_delete_time_mean : 0
bucket_delete_time_median : 0
bucket_delete_time_95 : 0
bucket_delete_time_99 : 0
bucket_delete_time_100 : 0
bucket_put_acl_one : 0
bucket_put_acl_total : 0
bucket_put_acl_time_mean : 0
bucket_put_acl_time_median : 0
bucket_put_acl_time_95 : 0
bucket_put_acl_time_99 : 0
bucket_put_acl_time_100 : 0
user_create_one : 1
user_create_total : 1
user_create_time_mean : 41874
user_create_time_median : 41874
user_create_time_95 : 41874
user_create_time_99 : 41874
user_create_time_100 : 41874
user_update_one : 0
user_update_total : 0
user_update_time_mean : 0
user_update_time_median : 0
user_update_time_95 : 0
user_update_time_99 : 0
user_update_time_100 : 0
riakc_ping_one : 0
riakc_ping_total : 0
riakc_ping_time_mean : 0
riakc_ping_time_median : 0
riakc_ping_time_95 : 0
riakc_ping_time_99 : 0
riakc_ping_time_100 : 0
riakc_get_cs_bucket_one : 0
riakc_get_cs_bucket_total : 0
riakc_get_cs_bucket_time_mean : 0
riakc_get_cs_bucket_time_median : 0
riakc_get_cs_bucket_time_95 : 0
riakc_get_cs_bucket_time_99 : 0
riakc_get_cs_bucket_time_100 : 0
riakc_put_cs_bucket_one : 0
riakc_put_cs_bucket_total : 0
riakc_put_cs_bucket_time_mean : 0
riakc_put_cs_bucket_time_median : 0
riakc_put_cs_bucket_time_95 : 0
riakc_put_cs_bucket_time_99 : 0
riakc_put_cs_bucket_time_100 : 0
riakc_delete_cs_bucket_one : 0
riakc_delete_cs_bucket_total : 0
riakc_delete_cs_bucket_time_mean : 0
riakc_delete_cs_bucket_time_median : 0
riakc_delete_cs_bucket_time_95 : 0
riakc_delete_cs_bucket_time_99 : 0
riakc_delete_cs_bucket_time_100 : 0
riakc_get_cs_user_strong_one : 0
riakc_get_cs_user_strong_total : 0
riakc_get_cs_user_strong_time_mean : 0
riakc_get_cs_user_strong_time_median : 0
riakc_get_cs_user_strong_time_95 : 0
riakc_get_cs_user_strong_time_99 : 0
riakc_get_cs_user_strong_time_100 : 0
riakc_get_cs_user_one : 0
riakc_get_cs_user_total : 0
riakc_get_cs_user_time_mean : 0
riakc_get_cs_user_time_median : 0
riakc_get_cs_user_time_95 : 0
riakc_get_cs_user_time_99 : 0
riakc_get_cs_user_time_100 : 0
riakc_put_cs_user_one : 1
riakc_put_cs_user_total : 1
riakc_put_cs_user_time_mean : 15379
riakc_put_cs_user_time_median : 15379
riakc_put_cs_user_time_95 : 15379
riakc_put_cs_user_time_99 : 15379
riakc_put_cs_user_time_100 : 15379
riakc_get_manifest_one : 0
riakc_get_manifest_total : 0
riakc_get_manifest_time_mean : 0
riakc_get_manifest_time_median : 0
riakc_get_manifest_time_95 : 0
riakc_get_manifest_time_99 : 0
riakc_get_manifest_time_100 : 0
riakc_list_all_user_keys_one : 0
riakc_list_all_user_keys_total : 0
riakc_list_all_user_keys_time_mean : 0
riakc_list_all_user_keys_time_median : 0
riakc_list_all_user_keys_time_95 : 0
riakc_list_all_user_keys_time_99 : 0
riakc_list_all_user_keys_time_100 : 0
riakc_list_all_manifest_keys_one : 0
riakc_list_all_manifest_keys_total : 0
riakc_list_all_manifest_keys_time_mean : 0
riakc_list_all_manifest_keys_time_median : 0
riakc_list_all_manifest_keys_time_95 : 0
riakc_list_all_manifest_keys_time_99 : 0
riakc_list_all_manifest_keys_time_100 : 0
riakc_list_users_receive_chunk_one : 0
riakc_list_users_receive_chunk_total : 0
riakc_list_users_receive_chunk_time_mean : 0
riakc_list_users_receive_chunk_time_median : 0
riakc_list_users_receive_chunk_time_95 : 0
riakc_list_users_receive_chunk_time_99 : 0
riakc_list_users_receive_chunk_time_100 : 0
riakc_get_user_by_index_one : 1
riakc_get_user_by_index_total : 1
riakc_get_user_by_index_time_mean : 22776
riakc_get_user_by_index_time_median : 22776
riakc_get_user_by_index_time_95 : 22776
riakc_get_user_by_index_time_99 : 22776
riakc_get_user_by_index_time_100 : 22776
riakc_get_gc_keys_by_index_one : 0
riakc_get_gc_keys_by_index_total : 0
riakc_get_gc_keys_by_index_time_mean : 0
riakc_get_gc_keys_by_index_time_median : 0
riakc_get_gc_keys_by_index_time_95 : 0
riakc_get_gc_keys_by_index_time_99 : 0
riakc_get_gc_keys_by_index_time_100 : 0
riakc_get_cs_buckets_by_index_one : 0
riakc_get_cs_buckets_by_index_total : 0
riakc_get_cs_buckets_by_index_time_mean : 0
riakc_get_cs_buckets_by_index_time_median : 0
riakc_get_cs_buckets_by_index_time_95 : 0
riakc_get_cs_buckets_by_index_time_99 : 0
riakc_get_cs_buckets_by_index_time_100 : 0
stanchion_server_msgq_len : 0
waiting_time_mean : 9
waiting_time_median : 9
waiting_time_95 : 9
waiting_time_99 : 9
waiting_time_100 : 9

## Related Issues

Riak CS

- Enrich stats items [JIRA: RCS-217] #961
- Introduce Exometer #1165
- Add latency stats items to S3 API and velvet calls [JIRA: RCS-220] #1180
- Add latency stats for riak pb client operations [JIRA: RCS-243] #1189
- Add status around PB pools, memory, system and mochiweb [RCS-244] #1194
- Add stanchion stats test for API and command #1199

Stanchion

- Introduce metrics. #92
- Add stats to Stanchion #98
- Feature/stats2 #99


- [http://docs.basho.com/riakcs/latest/cookbooks/Monitoring-and-Metrics/]