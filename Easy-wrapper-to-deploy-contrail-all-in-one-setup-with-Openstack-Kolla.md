Deploy Kolla containers using contrail-kolla-ansible and contrail containers using contrail-ansible-deployer
```
1. Setup base host
2. Configure the entries in easy_wrapper/inventory/group_vars/all.yml
3. Deploy Contrail and Kolla-Ocata containers
```

# 1. Setup base host

The steps given below assume a **Centos 7.4** base host

```
yum -y install git
ssh-keygen
```

Copy the contents of /root/.ssh/id_rsa.pub file and put it in /root/.ssh/authorized_keys

Login as root to make sure passwordless access works for root login

```
git clone https://github.com/ramprackash/contrail-ansible-deployer.git
```

# 2. Configure the entries in easy_wrapper/inventory/group_vars/all.yml.
Please make the modifications here according to your system
```
cd /contrail-ansible-deployer/easy_wraper/inventory/group_vars
vi all.yml
```

```
orchestrator: openstack
openstack_sku: ocata
ansible_password: c0ntrail123

# Refer here for a list of all possible parameters that can be given under
# kolla_globals:
# https://github.com/Juniper/contrail-kolla-ansible/blob/contrail/ocata/etc/kolla/globals.yml
kolla_globals:
  kolla_internal_vip_address: 192.168.1.60
  kolla_external_vip_address: 192.168.1.60
  contrail_api_interface_address: 192.168.1.60
  network_interface: "eth1"
  kolla_external_vip_interface: "eth1"

# Uncomment this to distribute roles. 
openstack_roles:
  control:
    - "192.168.1.60"
  network:
    - "192.168.1.60"
  compute:
    - "192.168.1.60"
  storage:
    - "192.168.1.60"
  monitoring:
    - "192.168.1.60"
  deployment:
    - "192.168.1.60"

# Customize your contrail parameters by giving options under contrail_configuration.
# Refer here for a list of all possible parameters that can be tweaked:
# https://github.com/Juniper/contrail-container-builder/blob/master/containers/base/common.sh
contrail_config:
  inventory_hosts: |
    container_hosts:
      hosts:
        192.168.1.60:
           "ansible_connection: local"
  contrail_all:
    CONFIGURE_VMS: true
    CONTAINER_VM_CONFIG:
      network:
          ntpserver: 10.84.5.100
  container_hosts_openstack:
    contrail_configuration:
      CONTRAIL_VERSION: master-20180210000007-centos7-ocata
      CONTROLLER_NODES: 192.168.1.60
      KEYSTONE_AUTH_HOST: 192.168.1.60
      PHYSICAL_INTERFACE: eth2
      VROUTER_GATEWAY: 192.168.10.1
    roles:
      192.168.1.60:
        - config_database
        - config
        - control
        - webui
        - analytics
        - analytics_database
        - vrouter
```

# 3. Deploy Contrail and Kolla-Ocata containers
  ```
    cd contrail-ansible-deployer/easy_wrapper
    ./provision_contrail.sh
  ```
  

