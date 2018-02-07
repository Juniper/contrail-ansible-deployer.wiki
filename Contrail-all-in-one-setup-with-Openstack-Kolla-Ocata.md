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
    yum install -y epel-release
    yum -y remove python-jinja2
    yum -y install centos-release-openstack-ocata
    yum -y install ansible-2.3.1.0
    yum -y install python-oslo-config
    yum -y install git
    yum -y install net-tools
    yum -y install wget
```
#### 1.2 This is required for "keepalived" to work:
```
    modprobe ip_vs
```

#### 1.3 Get interface-name, ip-address and vrouter-gateway information:
```
    # Get interface name and ip address
      ip address
    # Get the gateway
      ip route | grep default | awk '{print $3}'
```

# 2. Setup Kolla

#### 2.1 Get contrail-kolla-ansible for kolla/ocata
```
git clone https://github.com/Juniper/contrail-kolla-ansible.git
cd contrail-kolla-ansible && git checkout contrail/ocata
```

#### 2.2 OVERWRITE this file contrail-kolla-ansible/etc/kolla/globals.yml to set your values
Edit ip-addr, interface-name and image_names_from_daily. 
Get build information from: hub.docker.com/r/opencontrailnightly/
```
kolla_internal_vip_address: "192.168.1.100"
kolla_external_vip_address: "192.168.1.100"
contrail_api_interface_address: "192.168.1.100"
network_interface: "eth0"
kolla_external_vip_interface: "eth0"

neutron_opencontrail_init_image_full: "opencontrailnightly/contrail-openstack-neutron-init:master-20180205195538-centos7-ocata"
nova_compute_opencontrail_init_image_full: "opencontrailnightly/contrail-openstack-compute-init:master-20180205195538-centos7-ocata"

openstack_release: "4.0.0"
neutron_plugin_agent: "opencontrail"
enable_haproxy: "no"

```

#### 2.3 Update hosts contrail-kolla-ansible/ansible/inventory/all-in-one
*There is no need to edit this file if you are running ansible directly on the all-in-one host*
```
# These initial groups are the only groups required to be modified. The
# additional groups are for more control of the environment.
[control]
localhost       ansible_connection=local

[network]
localhost       ansible_connection=local

[compute]
localhost       ansible_connection=local

[storage]
localhost       ansible_connection=local

[monitoring]
localhost       ansible_connection=local
```

#### 2.4 [ONLY for VM all-in-one: enable nested mode]
Enable qemu instead of kvm for nested HV (optional, only required if hosts are VMs)
```
cd ~/contrail-kolla-ansible/ansible
cat << EOF > ../etc/kolla/config/nova/nova-compute.conf
[libvirt]
virt_type=qemu
EOF
```
#### 2.5 Run kolla ansible bootstrap to install kolla requirements on the host

```
cd ~/contrail-kolla-ansible/ansible
ansible-playbook -i inventory/all-in-one -e@../etc/kolla/globals.yml -e@../etc/kolla/passwords.yml -e action=bootstrap-servers kolla-host.yml
```

# 3. Contrail preparation

#### 3.1 Get contrail-ansible-deployer
```
git clone http://github.com/Juniper/contrail-ansible-deployer
git checkout ff44e8a4a61b8c2a7fd31e44e755ed4a14249490
```

#### 3.2 Configure inventory contrail-ansible-deployer/inventory/hosts
Edit ip-addr
```
container_hosts:
  hosts:
    192.168.1.100:
      ansible_connection: local

```

#### 3.3 Create/update contrail container hosts ~/contrail-ansible-deployer/inventory/group_vars/container_hosts.yml
Edit ip-addr, vrouter-gateway, docker registry and docker tag (CONTRAIL_VERSION)
```
CONTAINER_REGISTRY: opencontrailnightly
contrail_configuration:
  CONTRAIL_VERSION: master-20180205195538-centos7-ocata
  CONTROLLER_NODES: 192.168.1.100
  CLOUD_ORCHESTRATOR: openstack
  AUTH_MODE: keystone
  KEYSTONE_AUTH_ADMIN_PASSWORD: c0ntrail123
  KEYSTONE_AUTH_HOST: 192.168.1.100
  KEYSTONE_AUTH_URL_VERSION: "/v3"
  RABBITMQ_NODE_PORT: 5673
  PHYSICAL_INTERFACE: eth0
  VROUTER_GATEWAY: 192.168.0.254
roles:
  192.168.1.100:
    configdb:
    config:
    control:
    webui:
    analytics:
    analyticsdb:
    vrouter:

```
*[Refer here for a list of all possible configuration parameters for contrail_configuration](https://github.com/Juniper/contrail-container-builder/blob/master/containers/base/common.sh)*

#### 3.4 Install Contrail requirements    
It is important to specify a working ntp server.    
```
ansible-playbook -e '{"CONFIGURE_VMS":true}' -e '{"CONTAINER_VM_CONFIG":{"network":{"ntpserver":"10.84.5.100"}}}' -t configure_vms -i inventory/ playbooks/deploy.yml
```


# 4. Deploy kolla containers

```
cd ~/contrail-kolla-ansible/ansible
ansible-playbook -i inventory/all-in-one -e@../etc/kolla/globals.yml -e@../etc/kolla/passwords.yml -e action=deploy site.yml
```

# 5. Deploy contrail containers

```
cd ~/contrail-ansible-deployer
ansible-playbook -e '{"CREATE_CONTAINERS":true}' -i inventory/ playbooks/deploy.yml
```

# 6. Create the /etc/kolla/admin-openrc.sh
```
cd ~/contrail-kolla-ansible/ansible
ansible-playbook -i inventory/all-in-one -e@../etc/kolla/globals.yml -e@../etc/kolla/passwords.yml -e action=deploy post-deploy.yml
```

# 7. Install Openstack client packages
```
cd ~/contrail-kolla-ansible/ansible
ansible-playbook -i inventory/all-in-one -e@../etc/kolla/globals.yml -e@../etc/kolla/passwords.yml -e action=deploy post-deploy-contrail.yml
```

# 8. Run openstack commands
```
source /etc/kolla/admin-openrc.sh
openstack network list
openstack image list
```
