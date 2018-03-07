
Deploying Kolla containers using contrail-kolla-ansible and contrail containers using contrail-ansible-deployer involves the following broad steps:

```
1. Setup base host
2. Deploy Openstack (kolla) and Contrail containers
```

# 1. Setup base host

The steps given below assume a **Centos 7.4** base host. 

#### 1.1 Install Ansible 

```
yum -y install epel-release 
yum -y install git ansible
```

#### 1.2 Clone contrail-ansible-deployer

```
cd
git clone http://github.com/Juniper/contrail-ansible-deployer
cd contrail-ansible-deployer
```

#### 1.3 Configure necessary parameters config/instances.yaml under appropriate parameters

Here's minimal configuration for single node, single interface all-in-one cluster. 


```
provider_config:
  bms:
    ssh_pwd: c0ntrail123
    ssh_user: root
    ntpserver: 10.84.5.100
    domainsuffix: local
instances:
  bms1:
    provider: bms
    ip: 192.168.1.51
    roles:
      config_database:
      config:
      control:
      analytics_database:
      analytics:
      webui:
      vrouter:
      openstack:
contrail_configuration:
  CONTAINER_REGISTRY: opencontrailnightly
  CONTRAIL_VERSION: master-centos7-ocata-bld-5
  CLOUD_ORCHESTRATOR: openstack
  VROUTER_GATEWAY: 192.168.1.1
  RABBITMQ_NODE_PORT: 5673
  PHYSICAL_INTERFACE: eth1
  AUTH_MODE: keystone
  KEYSTONE_AUTH_HOST: 192.168.1.51
  KEYSTONE_AUTH_URL_VERSION: /v3
kolla_config:
  kolla_globals:
    network_interface: eth1
    kolla_internal_vip_address: 192.168.1.51
    contrail_api_interface_address: 192.168.1.51
    enable_haproxy: no
  kolla_passwords:
    keystone_admin_password: c0ntrail123
```


**Notes:**
1. Provider configuration refers to the cloud provider where the contrail cluster is going to be hosted. For bare metal servers, the provider will be "bms".
2. Refer [here fore more details about fields in this file](https://github.com/Juniper/contrail-ansible-deployer/blob/master/README_v2.md#configuration)
3. Refer to the following files to know about what fields can be customized under the "kolla_globals" section for the open stack services and "contrail_configuration" section for contrail services:
*    [Kolla Globals File](https://github.com/Juniper/contrail-kolla-ansible/blob/contrail/ocata/etc/kolla/globals.yml.original)
*    [More Kolla Configs](https://github.com/Juniper/contrail-kolla-ansible/blob/contrail/ocata/ansible/group_vars/all.yml)
*    [Contrail Configuration Parameters](https://github.com/Juniper/contrail-container-builder/blob/master/containers/base/common.sh)
4. CONTAINER_REGISTRY can be set to your local docker registry if you are building your own containers. If not specified, it will try to pull the containers from docker hub.
   If a custom registry is specified, please note that you will have to specify the same registry under kolla_globals as "contrail_docker_registry". This is not automatically derived for now and will be done in a later code change.
5. CONTRAIL_VERSION, if not specified, will default to the "latest" tag. If you like a specific version from nightly builds, you can specify one of the tags found [here](https://hub.docker.com/r/opencontrailnightly/contrail-nodemgr/tags/)
6. Sample configurations for some other scenarios
* [Click here for multi-node multi-interface configuration](https://github.com/Juniper/contrail-ansible-deployer/wiki/Configuration-Sample-for-Multi-Node-Openstack-HA-and-Contrail-(multi-interface))
* [Click here for multi-node single-interface configuration](https://github.com/Juniper/contrail-ansible-deployer/wiki/Configuration-Sample-for-Multi-Node-Openstack-HA-and-Contrail-(single-interface))

#### 1.4 Install Contrail and Kolla requirements    

The following playbook installs packages on the deployer host as well as the target host required to bring up the kolla and contrail containers. 
    
```
ansible-playbook -i inventory/ playbooks/configure_instances.yml
```


# 2. Deploy contrail and kolla containers

```
ansible-playbook -i inventory/ -e orchestrator=openstack playbooks/install_contrail.yml

```

# 3 Run openstack commands

#### 3.1 Install open stack clients

The open stack clients were previously being automatically installed as part of the playbook run. But some dependent python libraries brought in as part of installing python docker compose libraries which now conflict with installing the python-openstackclients from Yum repos. The other option to get the python-openstackclient packages is installing through "pip" repos. But installing these pip packages can cause Ansible executable to crash because libraries being used by Ansible will also get changed. So the clients need to be installed manually using pip.

```
yum install -y gcc python-devel
pip install python-openstackclient
pip install python-ironicclient
```

#### 3.2 Test your setup with VM to VM ping
```
source /etc/kolla/admin-openrc.sh
wget http://download.cirros-cloud.net/0.4.0/cirros-0.4.0-x86_64-disk.img
openstack image create cirros2 --disk-format qcow2 --public --container-format bare --file cirros-0.4.0-x86_64-disk.img                                      
openstack network create testvn
openstack subnet create --subnet-range 192.168.100.0/24 --network testvn subnet1
openstack flavor create --ram 512 --disk 1 --vcpus 1 m1.tiny
NET_ID=`openstack network list | grep testvn | awk -F '|' '{print $2}' | tr -d ' '`
openstack server create --flavor m1.tiny --image cirros2 --nic net-id=${NET_ID} test_vm1
openstack server create --flavor m1.tiny --image cirros2 --nic net-id=${NET_ID} test_vm2
```

# Known Limitations
1. For now, there is no way to specify passwords for various openstack services. In case you need custom passwords for open stack services, follow the steps below instead of step 4 above (just after running the configure_instances.yml playbook). The contrail-kolla-ansible repo would have been checked out at the same folder where contrail-ansible-deployer repo is present.
    
    Edit "contrail-kolla-ansible/etc/kolla/passwords.yml" manually before running the "install_contrail.yml" playbook as given in [section 2](https://github.com/Juniper/contrail-ansible-deployer/wiki/Contrail-with-Ocata-Kolla---All-in-One#2-deploy-contrail-and-kolla-containers) above.

2. For multi-node deployments, there is a bug in kolla-ansible that will cause provisioning to fail. Fix for this bug is in the works. Track [the bug here](https://bugs.launchpad.net/juniperopenstack/+bug/1750068) to know current status.