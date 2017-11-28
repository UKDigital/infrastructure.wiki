# Gluster CNS

CNS Storage is provided by RedHat and wraps Gluster into pods, Heketi is used as an API to GlusterFS.


[[Installation|CNS-Storage#installation]]

[[Implementation|CNS-Storage#implementation]]
 
 [[Static provisioning|CNS-Storage#static provision]]

[[Heketi|CNS-Storage#heketi]]

## Installation

Basic install and config below and maybe some examples :D


Enable the repo 

    subscription-manager repos --enable=rh-gluster-3-for-rhel-7-server-rpms

Install the client and deploy tool

    yum install cns-deploy heketi-client

Install these iptables rules on all hosts in the storage cluster


    -A OS_FIREWALL_ALLOW -p tcp -m state --state NEW -m tcp --dport 24007 -j ACCEPT
    -A OS_FIREWALL_ALLOW -p tcp -m state --state NEW -m tcp --dport 24008 -j ACCEPT
    -A OS_FIREWALL_ALLOW -p tcp -m state --state NEW -m tcp --dport 2222 -j ACCEPT
    -A OS_FIREWALL_ALLOW -p tcp -m state --state NEW -m multiport --dports 49152:49664 -j ACCEPT


Create a new Openshift project called "gluster-storage"

Give privs to the containers,

    oadm policy add-scc-to-user privileged -z default
    oadm policy add-scc-to-user privileged -z router


Bring up the storage router,

    oadm router storage-project-router --replicas=1

Attach some VHD to each node in the cluster - disks must be of the same size and attached to every host.

Edit a topo file and customise to suit hosts and devices:

    {
    "clusters": [
        {
            "nodes": [
                {
                    "node": {
                        "hostnames": {
                            "manage": [
                                "ukdigitalsom01.ukdigital.test"
                            ],
                            "storage": [
                                "10.100.20.21"
                            ]
                        },
                        "zone": 1
                    },
                    "devices": [
                        "/dev/sdc"
                    ]
                },
                {
                    "node": {
                        "hostnames": {
                            "manage": [
                                "ukdigitalsom02.ukdigital.test"
                            ],
                            "storage": [
                                "10.100.20.22"
                            ]
                        },
                        "zone": 2
                    },
                    "devices": [
                        "/dev/sdc"
                    ]
                },
                {
                    "node": {
                        "hostnames": {
                            "manage": [
                                "ukdigitalsom03.ukdigital.test"
                            ],
                            "storage": [
                                "10.100.20.23"
                            ]
                        },
                        "zone": 3
                    },
                    "devices": [
                        "/dev/sdc"
                    ]
                }
            ]
        }
    ]
    }


Deploy the cluster as a privileged OpenShift user:


    cns-deploy -n gluster-storage -g topology.json


If deployment failed; check the route to the deploy-heketi pod, cns-deploy looks for "deploy-heketi-{namespace}.example.fqdn" it retrieves the FQDN from Openshift's master config.


Verify the installation was successful;

    export  HEKETI_CLI_SERVER=http://heketi-<project_name>.<sub_domain_name>
    heketi-cli topology info


## Implementation

### Static provision

To use gluster volumes you must add endpoints to the namespace you wish to use cns within;

    apiVersion: v1
    kind: Endpoints
    metadata:
    name: glusterfs-cluster
    subsets:
    - addresses:
    - ip: 10.100.20.21
    ports:
      - port: 1
    - addresses:
      - ip: 10.100.20.22
      ports:
      - port: 1
    - addresses:
      - ip: 10.100.20.23
      ports:
      - port: 1



Create the endpoint by running:
    
    oc -f endpoints.yaml

Verify by running:

    oc get endpoints

You'll also need a service

    apiVersion: v1
    kind: Service
    metadata:
      name: glusterfs-cluster
    spec:
      ports:
      - port: 1

Create the service

    oc create -f gluster-service.yaml

Verify it was created

    oc get service

Create 2G volume (or the size of your choice) and output the specification to a file, modify the file and replace the endpoint name. Insert the labels tag as shown.

    heketi-cli volume create --size=2 --persistent-volume-file=pv001.json


    {
      "kind": "PersistentVolume",
      "apiVersion": "v1",
      "metadata": {
        "name": "glusterfs-5ebe0572",
        "creationTimestamp": null
    "labels": {
          "storage-tier": "pink"
       }
      },
      "spec": {
        "capacity": {
          "storage": "2Gi"
    }, 
    "glusterfs": {
          "endpoints": "heketi-storage-endpoints",
          "path": "vol_5ebe0572d580888b82112acdee6749ea"
    },
    "accessModes": [
      "ReadWriteMany"
    ],
    "persistentVolumeReclaimPolicy": "Retain"
    },
      "status": {}
        }


Create the PV by running

    oc create -f pv001.json

Check for the PV 
    
    oc get pv

Create a persistant volume claim

    apiVersion: v1
    kind: PersistentVolumeClaim
    metadata:
    name: glusterfs-claim-npm
    spec:
      accessModes:
        - ReadWriteMany
      resources:
        requests:
          storage: 2Gi
        selector:
          matchLabels:
            storage-tier: pink


Bind the PVC to the PV

    oc create -f pvc.yaml


### Heketi

API reference is here: https://github.com/heketi/heketi/wiki/API

Currently it seems Heketi supports some things via the API and other things via the cli. nice.


## Querying the state of a brick (Total cap / free space)

    heketi-cli -s http://heketi-gluster-storage.ukdigital.test topology info

    --snip--
    Nodes:

	Node Id: 63df8b8fc681f9152129d41b36d33d2a
	State: online
	Cluster Id: 2592469b66348b5252756d0dbb9e6930
	Zone: 2
	Management Hostname: ukdigitalaom02.ukdigital.test
	Storage Hostname: 10.100.1.22
	Devices:
		Id:dc1abca4ab32827059d525a8d861e6ff   Name:/dev/sdd            State:online    Size (GiB):249     
    Used (GiB):27      Free (GiB):222
			Bricks:
				Id:ab3f63d02f66c55e107d6b41cb97592b   Size (GiB):2       Path: 
    /var/lib/heketi/mounts/vg_dc1abca4ab32827059d525a8d861e6ff/brick_ab3f63d02f66c55e107d6b41cb97592b/brick
				Id:f504a6edcfc23799cb74c3322c7347a2   Size (GiB):25      Path: 
    /var/lib/heketi/mounts/vg_dc1abca4ab32827059d525a8d861e6ff/brick_f504a6edcfc23799cb74c3322c7347a2/brick


You can then find more detailed info using 

    heketi-cli -s http://heketi-gluster-storage.ukdigital.test device info dc1abca4ab32827059d525a8d861e6ff
    Device Id: dc1abca4ab32827059d525a8d861e6ff
    Name: /dev/sdd
    State: online
    Size (GiB): 249
    Used (GiB): 27
    Free (GiB): 222
    Bricks:
    Id:ab3f63d02f66c55e107d6b41cb97592b   Size (GiB):2       Path: 
    /var/lib/heketi/mounts/vg_dc1abca4ab32827059d525a8d861e6ff/brick_ab3f63d02f66c55e107d6b41cb97592b/brick
    Id:f504a6edcfc23799cb74c3322c7347a2   Size (GiB):25      Path: 
    /var/lib/heketi/mounts/vg_dc1abca4ab32827059d525a8d861e6ff/brick_f504a6edcfc23799cb74c3322c7347a2/brick



## adding bricks

There are two ways to do this, my preferred way is to add to the topology.json file as this keeps a static representation of deployment.

Here's a sample topology file based on a real dev cluster

    {
    "clusters": [
        {
            "nodes": [
                {
                    "node": {
                        "hostnames": {
                            "manage": [
                                "ukdigitalaom01.ukdigital.test"
                            ],
                            "storage": [
                                "10.100.1.21"
                            ]
                        },
                        "zone": 1
                    },
                    "devices": [
                        "/dev/sdc"
                    ]
                },
                {
                    "node": {
                        "hostnames": {
                            "manage": [
                                "ukdigitalaom02.ukdigital.test"
                            ],
                            "storage": [
                                "10.100.1.22"
                            ]
                        },
                        "zone": 2
                    },
                    "devices": [
                        "/dev/sdc"
                    ]
                },
                {
                    "node": {
                        "hostnames": {
                            "manage": [
                                "ukdigitalaom03.ukdigital.test"
                            ],
                            "storage": [
                                "10.100.1.23"
                            ]
                        },
                        "zone": 3
                    },
                    "devices": [
                        "/dev/sdc"
                    ]
                }
            ]
        }
    ]
    }

## Configuring Heketi / Gluster dynamic provisioning 

It's possible to configure Heketi so when a PVC is requested for a new application the provisioning and creation of a new GlusterFS volume and associated PV object is dynamic.

First, you'll need to create a Storage class for Glusters dynamic provisioner.


    apiVersion: storage.k8s.io/v1beta1
    kind: StorageClass
    metadata:
    name: ukdigital-gluster  
     provisioner: kubernetes.io/glusterfs  
     parameters:
      resturl: "http://heketi-gluster-storage.ukdigital.test"
      restuser: "admin"
      


After you create the class within OpenShift you can verify with 

    oc describe storageclass ukdigital-gluster

Now a PVC can be created specifying our storage class

      {
      "kind": "PersistentVolumeClaim",
      "apiVersion": "v1",
      "metadata": {
      "name": "gluster-claim-001",
      "annotations": {
        "volume.beta.kubernetes.io/storage-class": "ukdigital-gluster"
        }
      },
      "spec": {
        "accessModes": [
          "ReadWriteOnce"
        ],
        "resources": {
          "requests": {
            "storage": "4Gi"
          }
        }
      }
    }


You can now utilise the claim in a pod, an example basic claim in a busybox pod is shown below

    apiVersion: v1
    kind: Pod
    metadata:
      name: busybox
    spec:
      containers:
        - image: busybox
          command:
            - sleep
            - "3600"
          name: busybox
          volumeMounts:
            - mountPath: /usr/share/busybox
              name: glusterpvc-test
      volumes:
        - name: glusterpvc-test
          persistentVolumeClaim:
            claimName: gluster-claim-001