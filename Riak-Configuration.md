MOSS uses secondary indexes, which currently require the leveldb backend. To enable this, change the storage backend from bitcask to leveldb:

    {storage_backend, riak_kv_bitcask_backend}

should be changed to:

    {storage_backend, riak_kv_eleveldb_backend}

More eleveldb tuning options can be found [here](http://wiki.basho.com/LevelDB.html).
