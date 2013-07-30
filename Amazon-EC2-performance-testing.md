## Introduction
In order to configure instances on EC2 to run riak and riak_cs, as well as perform benchmarking, we use [Ansible](http://ansibleworks.com/docs). In particular we use [Ansible-Riak-Benchmarking](https://github.com/basho/ansible-riak-benchmarking).

This document will describe the basics setting up clusters on Amazon EC2 and running benchmarks using Ansible. It will prescribe the minimum setup required to benchmark and link to more specific documentation as appropriate.

## Setting up a Riak CS cluster with HA-PROXY

### EC2 Setup
Launch a bunch of nodes on EC2 with your tool of choice. Make sure they are very beefy nodes. I've been using **cr1.8xlarge** nodes running Ubuntu 12.04.

All instances should be launched in the same security group. Ensure that you have port 22 (ssh) open to 0.0.0.0/0 for your security group. Also, open port 8080 to the 0.0.0.0/0 so you can talk to individual CS instances from the HTTP interface. 

### Modifying Ansible Config
Currently all configuration files live inside the repo and you will need to modify a few files in order to get ansible working properly on AWS. The files to modify are the following:
 
  * **projects/riakcs/inventory/hosts**: Defines all hosts in the system and gives them symbolic names
  * **projects/riakcs/inventory/group_vars/all**: All variables using symbolic hosts as described in the **hosts** file

#### Modifying the hosts file

 1. Under [riak_cluster] remove the IP addresses as currently configured and add one line for the public dns of each host you want to use as part of the cluster. Each line should have a **node_type** variable indicating that it is one of the following three types:
    * primary - all nodes attempt to join this node
    * last - this node commits cluster changes
    * middle - all other nodes

The riak_cluster section should look like the following when complete:

    [riak_cluster]
    ec2-54-227-34-31.compute-1.amazonaws.com node_type=primary
    ec2-54-227-41-156.compute-1.amazonaws.com node_type=middle
    ec2-54-227-41-157.compute-1.amazonaws.com node_type=middle
    ec2-54-227-41-158.compute-1.amazonaws.com node_type=middle
    ec2-184-73-104-243.compute-1.amazonaws.com node_type=last


#### Modifying group_vars/all