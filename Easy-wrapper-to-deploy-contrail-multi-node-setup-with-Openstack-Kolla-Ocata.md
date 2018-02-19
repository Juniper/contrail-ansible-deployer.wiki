Deploy Kolla containers using contrail-kolla-ansible and contrail containers using contrail-ansible-deployer
```
1. Setup base host
2. Configure the entries in easy_wrapper/inventory/group_vars/all.yml
3. Deploy Contrail and Kolla-Ocata containers
```

## 1. Setup base host

The steps given below assume a **Centos 7.4** base host

```
yum -y install git
```

```
git clone https://github.com/Juniper/contrail-ansible-deployer.git
```

**Since Ansible uses ssh to connect to the target nodes, ensure that there is ssh connectivity to the target hosts from the deployment server.**


## 2. Configure the entries in easy_wrapper/inventory/group_vars/all.yml.
Please make the modifications here according to your requirements. The minimal configuration required to bring up a multi node cluster with openstack and contrail roles as given below:

```
---
common_config:
  orchestrator: openstack
  openstack_sku: ocata
  contrail_build_tag: master-20180210000007-centos7-ocata

kolla_config:
  kolla_globals:
    kolla_internal_vip_address: 192.168.1.51
    kolla_external_vip_address: 192.168.1.51
    kolla_external_vip_interface: eth1
    contrail_api_interface_address: 192.168.1.52
    network_interface: "eth1"
  openstack_roles:
    control:
      - 192.168.1.51 ansible_ssh_pass=c0ntrail123
    network:
      - 192.168.1.51 ansible_ssh_pass=c0ntrail123
    compute:
      - 192.168.1.55 ansible_ssh_pass=c0ntrail123
    storage:
      - 192.168.1.51 ansible_ssh_pass=c0ntrail123
    monitoring:
      - 192.168.1.51 ansible_ssh_pass=c0ntrail123
    deployment:
      - 192.168.1.51 ansible_ssh_pass=c0ntrail123

contrail_config:
  hosts:
    - 192.168.1.52 ansible_ssh_pass=c0ntrail123
    - 192.168.1.53 ansible_ssh_pass=c0ntrail123
    - 192.168.1.54 ansible_ssh_pass=c0ntrail123
    - 192.168.1.55 ansible_ssh_pass=c0ntrail123
  contrail_all:
    CONFIGURE_VMS: true
    CONTAINER_VM_CONFIG:
      network:
          ntpserver: 10.84.5.100
  container_hosts_openstack:
    contrail_configuration:
      VROUTER_GATEWAY: 192.168.1.1
      PHYSICAL_INTERFACE: eth1
    roles:
      192.168.1.52:
        - config_database
        - config
        - control
        - webui
        - analytics
        - analytics_database
      192.168.1.53:
        - config_database
        - config
        - control
        - webui
        - analytics
        - analytics_database
      192.168.1.54:
        - config_database
        - config
        - control
        - webui
        - analytics
        - analytics_database
      192.168.1.55:
        - vrouter
```
Refer [here for an Openstack HA configuration](https://github.com/Juniper/contrail-ansible-deployer/wiki/Easy-Wrapper-Configuration-for-Openstack-HA-(single-interface))

For a more customizations, please refer to the following files for possible configuration parameters:

* [easy_wrapper/inventory/group_vars/all.yml](https://github.com/Juniper/contrail-ansible-deployer/blob/master/easy_wrapper/inventory/group_vars/all.yml)
* [All possible parameters under the "contrail_config" section](https://github.com/Juniper/contrail-container-builder/blob/c293ca2a755710d95406c0f1c7468feccb4b2661/containers/base/common.sh)
* [All possible parameters under the "kolla_globals" section](https://github.com/Juniper/contrail-kolla-ansible/blob/contrail/ocata/ansible/group_vars/all.yml)

## 3. Deploy Contrail and Kolla-Ocata containers
  ```
    cd contrail-ansible-deployer/easy_wrapper
    ./provision_contrail.sh
  ```
  
# Known LImitations
1. There is a bug in launching multiple open stack nodes that prevent launching of the neutron_init and compute_init containers from being launched on all open stack nodes. Instead these containers are launched only on the first open stack node. So neutron_server and nova_compute containers will keep restarting. Fix is in the works. For now, restrict open stack nodes to only one.
2. For now, there is no way to specify passwords for various openstack services. In case you need custom passwords for open stack services, follow the steps below instead of step 3 above:
  ```
    cd contrail-ansible-deployer/easy_wrapper
    ansible-playbook -i inventory/hosts playbooks/site.yml
  ```
   
Now, edit "contrail-kolla-ansible/etc/kolla/passwords.yml" manually before running the "provision_contrail.sh" script as given in step 3 above.

3. Multi-interface configurations have not been tested yet and are not supported at this point using the easy_wrapper script. Use contrail-ansible-deployer and contrail-kolla-ansible directly to deploy multi-interface configurations until this is tested and supported with easy_wrapper interface.