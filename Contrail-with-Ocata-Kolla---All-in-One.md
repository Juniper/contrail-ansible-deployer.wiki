# Instructions for installing Contrail Micro Services with Kolla

Deploy Kolla containers using contrail-kolla-ansible and contrail containers using contrail-ansible-deployer
```
1. Setup base host
2. Setup Kolla
3. Setup Contrail
4. Deploy Kolla containers
5. Deploy Contrail containers
```

# 1. Setup base host

The steps given below assume a **Centos 7.4** base host. 

#### 1.1 Install Ansible 2.3 
(centos by default will install 2.4 which does not work with kolla playbooks). Also the kolla playbooks require version 2.8 or greater of the jinja2 library. So make sure ansible and jinja2 are installed from the centos-release-openstack-ocata repositories.
```
yum -y install epel-release
yum -y remove python-jinja2
yum -y install centos-release-openstack-ocata
yum -y install ansible-2.3.1.0
```

# 2. Contrail preparation

#### 2.1 Get contrail-ansible-deployer
```
cd
git clone http://github.com/Juniper/contrail-ansible-deployer
cd contrail-ansible-deployer
```

#### 2.2 Configure necessary parameters config/instances.yaml under appropriate parameters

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
      openstack_control:
      openstack_network:
      openstack_storage:
      openstack_monitoring:
      openstack_compute:
  bms2:
    provider: bms
    ip: 192.168.1.52
    roles:
      config_database:
      config:
      control:
      analytics_database:
      analytics:
      webui:
      vrouter:
      openstack_control:
      openstack_network:
      openstack_storage:
      openstack_monitoring:
      openstack_compute:
  bms3:
    provider: bms
    ip: 192.168.1.53
    roles:
      config_database:
      config:
      control:
      analytics_database:
      analytics:
      webui:
      vrouter:
      openstack_control:
      openstack_network:
      openstack_storage:
      openstack_monitoring:
      openstack_compute:
contrail_configuration:
  CONTAINER_REGISTRY: opencontrailnightly
  CONTRAIL_VERSION: latest
  CLOUD_ORCHESTRATOR: openstack
  VROUTER_GATEWAY: 192.168.10.1
  PHYSICAL_INTERFACE: eth2
kolla_config:
  kolla_globals:
    kolla_internal_vip_address: 192.168.1.160
    contrail_api_interface_address: 192.168.1.60
    network_interface: "eth1"
    enable_haproxy: "yes"
```

#### 3.3 Create/update contrail container hosts ~/contrail-ansible-deployer/inventory/group_vars/container_hosts.yml
Edit ip-addr, vrouter-gateway, docker registry and docker tag (CONTRAIL_VERSION)
```
contrail_configuration:
  CONTAINER_REGISTRY: michaelhenkel
  CONTRAIL_VERSION: 5.0.0-134-centos7-ocata
  CONTROLLER_NODES: 192.168.1.100
  CLOUD_ORCHESTRATOR: openstack
  AUTH_MODE: keystone
  KEYSTONE_AUTH_ADMIN_PASSWORD: c0ntrail123
  KEYSTONE_AUTH_HOST: 192.168.1.100
  KEYSTONE_AUTH_URL_VERSION: "/v3"
  RABBITMQ_NODE_PORT: 5673
  PHYSICAL_INTERFACE: eth0
  VROUTER_GATEWAY: 192.168.1.254
roles:
  192.168.1.100:
    config_database:
    config:
    control:
    webui:
    analytics:
    analytics_database:
    vrouter:

```
*Note:
1. Provider configuration refers to the cloud provider where the contrail cluster is going to be hosted. For bare metal servers, the provider will be "bms".
2. Refer [here fore more details about fields in this file](https://github.com/Juniper/contrail-ansible-deployer/blob/master/README_v2.md)
3. Refer to the following files to know about what fields can be customized under the "kolla_globals" section for the open stack services:
    [Kolla Globals File](https://github.com/Juniper/contrail-kolla-ansible/blob/contrail/ocata/etc/kolla/globals.yml.original)
    [More Kolla Configs](https://github.com/Juniper/contrail-kolla-ansible/blob/contrail/ocata/ansible/group_vars/all.yml)

#### 3.4 Install Contrail and Kolla requirements    
It is important to specify a working ntp server.    
```
ansible-playbook -i inventory/ playbooks/configure_instances.yml
```


# 4. Deploy contrail and kolla containers

```
ansible-playbook -i inventory/ -e orchestrator=openstack playbooks/configure_instances.yml

```

# 5. Run openstack commands
```
source /etc/kolla/admin-openrc.sh
openstack network list
openstack image list
```

# 9. Test your setup with VM to VM ping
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