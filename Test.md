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

## 2. Configure the entries in easy_wrapper/inventory/group_vars/all.yml.
Please make the modifications here according to your requirements. The minimal configuration required to bring up an all-in-one node with openstack and contrail roles on the same node is given below:

```
---
common_config:
  orchestrator: openstack
  openstack_sku: ocata
  contrail_build_tag: "master-20180210000007-centos7-ocata"
  target_nodes:
    - 192.168.1.60 ansible_connection=local

contrail_config:
  contrail_all:
    CONFIGURE_VMS: true
    CONTAINER_VM_CONFIG:
      network:
          ntpserver: 10.84.5.100
  container_hosts_openstack:
    contrail_configuration:
      PHYSICAL_INTERFACE: eth1
      VROUTER_GATEWAY: 192.168.1.1
                    
```

For a more customized configuration, please refer to [easy_wrapper/inventory/group_vars/all.yml](https://github.com/Juniper/contrail-ansible-deployer/blob/master/easy_wrapper/inventory/group_vars/all.yml) for all possible configuration parameters

## 3. Deploy Contrail and Kolla-Ocata containers
  ```
    cd contrail-ansible-deployer/easy_wrapper
    ./provision_contrail.sh
  ```
  
# Known LImitations
1. For now, there is no way to specify passwords for various openstack services. In case you need custom passwords for open stack services, follow the steps below instead of step 3 above:
  ```
    cd contrail-ansible-deployer/easy_wrapper
    ansible-playbook -i inventory/hosts playbooks/site.yml
  ```
   
Now, edit "contrail-kolla-ansible/etc/kolla/passwords.yml" manually before running the "provision_contrail.sh" script as given in step 3 above.

2. Multi-node/Multi-interface configurations have not been tested yet and are not supported at this point.