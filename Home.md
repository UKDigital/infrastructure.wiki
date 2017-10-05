# UK Digital Infrastructure
In order to use the Ansible and Vagrant environments included in this repository as described, the user will need to configure their environments accordingly. It has been designed to be minimally disruptive to each user's computing environment while being agnostic of platform. 

## Computing Environment

A RHEL7 OpenShift cluster is configured with Vagrant and VirtualBox on a local computer for development and testing purposes. In order to setup this environment, one needs to:

*  Create a [Red Hat Enterprise Linux Developer Suite Subscription](https://www.redhat.com/apps/store/developers/rhel_developer_suite.html)
*  Download and install VirtualBox
*  Download and install VirtualBox extension pack
*  Download and install Vagrant
*  Clone the ukdigital/infrastructure Git repository
*  Download the [secnix/rhel7](https://atlas.hashicorp.com/secnix/boxes/rhel7)

### If you are using Homebrew
```
$ brew cask install vagrant virtualbox virtualbox-extension-pack
...
```

### Virtualbox

After you have installed Virtualbox and the Extension Pack, you need to add a host-only network by editing Virtualbox Preferences > Network > Host-only Networks. Add "vboxnet0" with the IPv4 Address of 10.100.0.254, IPv4 Network Mask of 255.255.0.0 and disable DHCP Server.

### Vagrant

After the software is installed, you may create the environment. Simply change directories to the appropriate directory in the ukdigital/infrastructure clone. Install the correct Vagrant plugins.

```
$ vagrant plugin install vagrant-reload
...
$ vagrant plugin install vagrant-dotvm
...
$ vagrant plugin install vagrant-service-manager
# This is only if you want Vagrant to manage RedHat subscriptions
$ vagrant plugin install vagrant-registration
...
```

Add the secnix/rhel7 box to your Vagrant cache.

```
$ vagrant box add secnix/rhel7
...
```

### SSH

Now that Vagrant and Virtualbox are configured, you need to ensure a private SSH key exists in your home directory as `~/.ssh/id_rsa`; otherwise, create one. If the key is to be used in a production or sensitive environment, please create passphrase protected.

```
$ ssh-keygen -b 4096
...
```

Edit the ~/.ssh/config to disable host key checking and use a keepalive:

```
Host *
  StrictHostKeyChecking no
  ServerAliveInterval 60
```

### Clone Git Repos

In your home directory, or any directory of your choice, prepare a place to clone the project's source. In the examples, we will use ~/repo/ukdigital.

```
$ mkdir -p ~/repo/ukdigital && cd ~/repo/ukdigital
$ git clone https://github.com/ukdigital/infrastructure.git
```

In order to build the OpenShift cluster instances, it is necessary to clone the openshift-ansible.git repository. It is important to make it a sibling of ukdigital.

```
$ cd ~/repo
$ git clone https://github.com/openshift/openshift-ansible.git
```

Finally, create a file in ukdigital/vagrant/lite/variables/personal.yaml with the following contents. Clearly, replace the values with your login credentials. This file is ignored by Git and cannot be committed.

```
---
rh_username: "redhat_login@email.addr"
rh_password: "password"
```

## Operations

You are now ready to instantiate the environment. Ensure you have a fast, reliable internet connection. Navigate to the ukdigital/vagrant/lite directory in the repository clone and issue the following command:

```
$ vagrant group up ipa
...
$ vagrant group up os-app
...
```

If you installed vagrant-subscription, you will be prompted for your Red Hat username and password to subscribe the hosts to Red Hat in order to download updates and official packages. The plugin does not read the personal.yaml file you created above. Instead, it reads from environment variables SUB_USERNAME and SUB_PASSWORD which you can feel free to create and export yourself. If you create these, you will no longer be prompted for your username and password on up, halt and destroy Vagrant operations.

```
ukdigitalipa01: Would you like to register the system now (default: yes)? [y|n]y
ukdigitalipa01: username: redhat_login@email.addr
ukdigitalipa01: password:
```

Create a virtual environment for not changing the configuration of your platform:

```
// Prereqs:
 
// If you have a version of Python's "six" pre 1.5 -- which OS X does -- you will need to use Virtualenv.
// http://docs.python-guide.org/en/latest/dev/virtualenvs/
 
// Please note, advanced use cases such as `brew` on OS X allow the environment to completely isolate from the
// system Python installation. For more information you can search the web for `brew link --overwrite python`.

// Any issues with below see: http://pip.readthedocs.io/en/stable/installing/
$ curl http://peak.telecommunity.com/dist/ez_setup.py -o - | sudo python
$ sudo easy_install pip
$ sudo -H pip install virtualenv
$ virtualenv venv
New python executable in /Users/jcook/tmp/venv/bin/python
Installing setuptools, pip, wheel...done.
$ source venv/bin/activate
 
// Install Openstack CLI tools
// http://docs.openstack.org/cli-reference/common/cli_install_openstack_command_line_clients.html
// If you use brew
(venv) hostname:dir jcook$ brew install gmp
...
(venv) hostname:dir jcook$ env "CFLAGS=-I/usr/local/include -L/usr/local/lib" pip install ansible python-openstackclient shade python-systemd pyOpenSSL
...

// For ease of use with SSH
$ cat << __EOF__ > ~/.ssh/config
Host *
  StrictHostKeyChecking no
  ServerAliveInterval 60
__EOF__
```

You can now begin configuring the virtual instances.

At this point, you will have five virtual machines running locally. They are simply RHEL7 instances that need configuring in accorance with our base build. In order to do this, you will need to have created your virtual environment. You need to ensure that your local key is added to the keychain, or `ssh-add` if not. Change directories to ukdigital/vagrant/lite and issue the following command. Please note, you will be prompted for your RedHat credentials:

```
(venv) $ ansible-playbook -u vagrant -i hosts/ukdigital -l ukdigital-mgmt-ipa,ukdigital-app-openshift ukdigital-platforms.yaml
```

Now, all instances are UK Digital base build. Continue and configure the centralised services. You will be prompted to enter a password for IPA services. You can make this anything you want since this is a development environment:

```
(venv) $ ansible-playbook -u vagrant -i hosts/ukdigital -l ukdigital-mgmt-ipa ukdigital-ipaserver.yaml
```

After successful completion, naming and centralised authentication are in place. You can continue creating the environment by issuing the following command followed by fetching your favourite beverage:

```
(venv) $ ansible-playbook -u vagrant -i hosts/ukdigital-app_openshift ukdigital-openshift.yaml
```

Now, you may enter the master and check the nodes are ready.

```
$ vagrant ssh ukdigitalaom01
[root@ukdigitalaom01 ~]# oc get nodes
NAME                                              STATUS    AGE
ukdigitalaom01.licensing.service.trade.gov.uk.test   Ready     2d
ukdigitalaon01.licensing.service.trade.gov.uk.test   Ready     2d
ukdigitalaon02.licensing.service.trade.gov.uk.test   Ready     2d
```

You may see your unit subsciptions here. When destroying and halting the environments, the Vagrant plugin you intially installed will release the subscriptions.

```
$ vagrant group halt os-app
==> ukdigitalaom01: Unregistering box with vagrant-registration...
==> ukdigitalaom01: Attempting graceful shutdown of VM...
...
```

Finally, you can enter the jump host and create a SOCKS5 proxy, configure your browser to use SOCKS5 localhost:8443 with DNS and browse the UK Digital environment running in Vagrant:

```
$ ssh -A -D 8443 -p 2222 vagrant@127.0.0.1
```