From time to time, common issues occur, and you need an operational procedure. Sometimes the operation procedure is hard to find. In times like this, have a look here. 

## Delete all exited containers

```
# docker rm $(docker ps -aq -f status=exited)
```

## [Add a NIC](https://docs.microsoft.com/en-us/cli/azure/vm/nic?toc=%2Fazure%2Fvirtual-network%2Ftoc.json&view=azure-cli-latest#add) to an instance

In order to edit a machine with a single network interface, the machine must be stopped-deallocated. 

```
justin_cook@Azure:~$ az vm stop -g OpenShiftV3_dev3 --name ukdigitalawx01
{
  "endTime": "2017-11-16T15:38:10.452328+00:00",
  "error": null,
  "name": "cdbced52-b249-4e90-af29-c7658669b458",
  "startTime": "2017-11-16T15:37:49.295939+00:00",
  "status": "Succeeded”
}
justin_cook@Azure:~$ az vm deallocate -g OpenShiftV3_dev3 --name ukdigitalawx01
{
  "endTime": "2017-11-16T15:49:27.535009+00:00",
  "error": null,
  "name": "1240a2b0-de6f-46bc-996a-653627255c3f",
  "startTime": "2017-11-16T15:49:26.050602+00:00",
  "status": "Succeeded"
}
```

At this point, you can list the attached NICs. If you need to -- and you most certainly will -- detach one before you add one, then this will be necessary.

```
justin_cook@Azure:~$ az vm nic list -g OpenShiftV3_dev3 --vm-name ukdigitalawx01
[
  {
    "id": "/subscriptions/58d88898-e823-4471-93fd-7b16a05b60e1/resourceGroups/OpenShiftV3_dev3/providers/Microsoft.Network/networkInterfaces/ukdigitalawx01857",
    "primary": null,
    "resourceGroup": "OpenShiftV3_dev3"
  }
]
```

An instance must have a NIC attached. So, before you remove the attached NIC, attach the new NIC.

```
justin_cook@Azure:~$ az vm nic add -g OpenShiftV3_dev3 --vm-name ukdigitalawx01 --nics ukdigitalawx01-nic
[
  {
    "id": "/subscriptions/58d88898-e823-4471-93fd-7b16a05b60e1/resourceGroups/OpenShiftV3_dev3/providers/Microsoft.Network/networkInterfaces/ukdigitalawx01857",
    "primary": true,
    "resourceGroup": "OpenShiftV3_dev3"
  },
  {
    "id": "/subscriptions/58d88898-e823-4471-93fd-7b16a05b60e1/resourceGroups/OpenShiftV3_dev3/providers/Microsoft.Network/networkInterfaces/ukdigitalawx01-nic",
    "primary": false,
    "resourceGroup": "OpenShiftV3_dev3"
  }
]
```

Detach the NIC.

```
justin_cook@Azure:~$ az vm nic remove -g OpenShiftV3_dev3 --vm-name ukdigitalawx01 --nics ukdigitalawx01857
[
  {
    "id": "/subscriptions/58d88898-e823-4471-93fd-7b16a05b60e1/resourceGroups/OpenShiftV3_dev3/providers/Microsoft.Network/networkInterfaces/ukdigitalawx01-nic",
    "primary": true,
    "resourceGroup": "OpenShiftV3_dev3"
  }
]
```

Finally, start the machine.

```
justin_cook@Azure:~$ az vm start -g OpenShiftV3_dev3 --name ukdigitalawx01
{
  "endTime": "2017-11-16T15:53:49.849385+00:00",
  "error": null,
  "name": "75aa8596-def1-4a21-baf3-9a52086794ee",
  "startTime": "2017-11-16T15:53:04.520957+00:00",
  "status": "Succeeded"
}
```

## Add a host to IPA server

```
# yum install ipa-client
...
# ipa-client-install --domain=paas.education.gov.uk.test --enable-dns-updates --mkhomedir -padmin@PAAS.EDUCATION.GOV.UK.TEST --realm=PAAS.EDUCATION.GOV.UK.TEST --force-ntpd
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