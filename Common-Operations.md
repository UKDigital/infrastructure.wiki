From time to time, common issues occur, and you need an operational procedure. Sometimes the operation procedure is hard to find. In times like this, have a look here. 

## Delete all exited containers

```
# docker rm $(docker ps -aq -f status=exited)
```

## Recover etcd member

1. Stop the nonworking process and remove the local cache.

```
# systemctl stop etcd_container.service
# rm -fr /var/lib/etcd
```

2. Find the member id.  

```
# export ETCDCTL_CA_FILE=/etc/etcd/ca.crt
# etcdctl --endpoints=https://ukdigitalaom22.paas.education.gov.uk.test:2379 cluster-health
member 3c035cd4c03ed858 is healthy: got healthy result from https://10.100.2.23:2379
member ae23ef43ecbcbd53 is healthy: got healthy result from https://10.100.2.22:2379
member aef55eba12f31052 is healthy: got healthy result from https://10.100.2.21:2379
```

2. Remove the member. 

```
# etcdctl --endpoints=https://ukdigitalaom22.paas.education.gov.uk.test:2379 member remove aef55eba12f31052
```

3. Add the member you halted, removed and cleared the cache. 

```
# etcdctl -C https://10.100.2.22:2379 --ca-file=/etc/etcd/ca.crt --cert-file=/etc/etcd/peer.crt --key-file=/etc/etcd/peer.key member add ukdigitalaom21.paas.education.gov.uk.test https://10.100.2.21:2380
Added member named ukdigitalaom21.paas.education.gov.uk.test with ID a595a12751c3e41f to cluster

ETCD_NAME="ukdigitalaom21.paas.education.gov.uk.test"
ETCD_INITIAL_CLUSTER="ukdigitalaom23.paas.education.gov.uk.test=https://10.100.2.23:2380,ukdigitalaom21.paas.education.gov.uk.test=https://10.100.2.21:2380,ukdigitalaom22.paas.education.gov.uk.test=https://10.100.2.22:2380"
ETCD_INITIAL_CLUSTER_STATE="existing"
```

4. Edit the /etc/etcd/etcd.conf file to match variables returned in step 3. 

5. Start the etcd member and it will rejoin the cluster.

```
# systemctl start etcd_container.service
```