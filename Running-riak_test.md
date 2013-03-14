## Instructions Overview

1. determine your riak_test home directory. default: $HOME/rt
1. install kerl or individual OTPS.
1. setup s3cmd.cfg or individual download riak_ee, riak_cs & stanchion packages.
1. setup release and current version riak_cs
1. run riak_test

## Requirement

You have to install following OTPs or kerl:

### OTPs

- R14B04
- R15B01

and set env.

```
export R14B04=/usr/local/erlang/OTP_R14B04
export R15B01=/usr/local/erlang/OTP_R15B01
```

### kerl

You have to do nothing.

`rtdev-build-release.sh` attempts to download kerl if it is not installed. 

### riak_ee, riak_cs and stanchion packages 

- 1.2.2
- 1.1.0
- 1.0.1


### configuration file

~/.riak_test.config

```erlang
{rtdev, [
    {rt_deps, [
               "/usr/local/src/riak_ee/deps",
               "/usr/local/src/riak_cs/deps",
               "/usr/local/src/stanchion/deps",
               "deps"
              ]},
    {rt_retry_delay, 500},
    {rt_harness, rtdev},
    {rtdev_path, [{root, "/Users/kazuhiro/rt/riak"},
                  {current, "/Users/kazuhiro/rt/riak/current"},
                  {previous, "/Users/kazuhiro/rt/riak/riak-1.2.1"},
                  {legacy, "/Users/kazuhiro/rt/riak/riak-1.1.4"},

                  {ee_root, "/Users/kazuhiro/rt/riak_ee/"},
                  {ee_current, "/Users/kazuhiro/rt/riak_ee/current"},
                  {"1.2.1-ee", "/Users/kazuhiro/rt/riak_ee/riak_ee-1.2.1"},
                  {"1.1.4-ee", "/Users/kazuhiro/rt/riak_ee/riak_ee-1.1.4"},

                  {cs_root, "/Users/kazuhiro/rt/riak_cs/"},
                  {cs_current, "/Users/kazuhiro/rt/riak_cs/current"},
                  {"1.2.2-cs", "/Users/kazuhiro/rt/riak_cs/riak-cs-1.2.2"},
                  {"1.1.0-cs", "/Users/kazuhiro/rt/riak_cs/riak-cs-1.1.0"},
                  {"1.0.1-cs", "/Users/kazuhiro/rt/riak_cs/riak-cs-1.0.1"},

                  {stanchion_root, "/Users/kazuhiro/rt/stanchion"},
                  {stanchion_current, "/Users/kazuhiro/rt/stanchion/current"},
                  {"1.2.2-stanchion", "/Users/kazuhiro/rt/stanchion/stanchion-1.2.2"},
                  {"1.1.0-stanchion", "/Users/kazuhiro/rt/stanchion/stanchion-1.1.0"},
                  {"1.0.1-stanchion", "/Users/kazuhiro/rt/stanchion/stanchion-1.0.1"}
                 ]}
]}.
```

## Getting Started

### setting up Riak

*this instruction is needed to test.*
```
git clone git@github.com:basho/riak_test.git
cd riak_test
export CURRENT_OTP=/usr/local/erlang/OTP_R15B01
bin/rtdev-all.sh
```

### Setting up RiakEDS

```
git checkout git@github.com:basho/riak_ee.git
cd riak_ee
make rel devrel
```

```
mkdir -p ~/rt/riak_ee
./riak_test/bin/rteedev-build-releases.sh
./riak_test/bin/rteedev-setup-releases.sh
./riak_test/bin/rteedev-current.sh
```


### Setting up Stanchion

```
git checkout git@github.com:basho/stanchion.git
cd stanchion
make rel devrel
```

```
mkdir -p ~/rt/stanchion
./riak_test/bin/rtdev-build-releases.sh
./riak_test/bin/rtdev-setup-releases.sh
./riak_test/bin/rtdev-current.sh
```

### Setting up RiakCS

```
git checkout git@github.com:basho/riak_cs.git
cd riak_cs
make rel stagedevrel
```

check if you have proper ~/.s3cmd.cfg for basho account or download packages in current directory manually.

```
mkdir -p ~/rt/riak_cs
./riak_test/bin/rtdev-build-releases.sh
./riak_test/bin/rtdev-setup-releases.sh
./riak_test/bin/rtdev-current.sh
```

### Starting riak_test

```
cd your-path/riak_cs
make compile-riak-test

cd your-path/riak_test
make
./riak_test -c rtdev -d /your-riak_cs-path/riak_test/ebin -t /your-riak_cs-path/ebin
```