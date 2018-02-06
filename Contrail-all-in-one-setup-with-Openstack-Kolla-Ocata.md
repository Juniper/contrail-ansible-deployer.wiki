# Instructions for installing Contrail Micro Services with Kolla

Deploy Kolla containers using contrail-kolla-ansible and contrail containers using contrail-ansible-deployer
```
1. Setup base host
2. Setup Kolla
3. Setup Contrail
4. Deploy Kolla containers
5. Deploy Contrail containers
```

# Setup base host

The steps given below assume a **Centos 7.4** base host. 

1. Install Ansible 2.3 (centos by default will install 2.4 which does not work with kolla playbooks). Also the kolla playbooks require version 2.8 or greater of the jinja2 library. So make sure ansible and jinja2 are installed from the centos-release-openstack-ocata repositories.
```
    yum install -y epel-release
    yum -y remove python-jinja2
    yum -y install centos-release-openstack-ocata
    yum -y install ansible-2.3.1.0
    yum -y install python-oslo-config
    yum -y install git
```
2. This is required for "keepalived" to work:
```
    modprobe ip_vs
```

## The process

- pull contrail-ansible playbooks for kolla
- configure kolla ansible
- run kolla ansible bootstrap
- pull contrail-ansible-deployer playbooks for contrail
- configure contrail ansible
- run contrail ansible bootstrap
- deploy kolla containers
- deploy contrail containers

### Kolla preparation

#### Get contrail-kolla-ansible for kolla
```
git clone https://github.com/Juniper/contrail-kolla-ansible.git
cd contrail-kolla-ansible && git checkout contrail/ocata
```

#### Configure kolla ansible

# Setting required parameters in the inventory
1. Ensure the following parameters are set in contrail-kolla-ansible/etc/kolla/globals.yml:
```yaml
    # This is the IP address where contrail services are running - will be used to configure the contrail neutron plugin
    contrail_api_interface_address: 192.168.1.50

    # The kolla containers from stable/ocata use tag 4.0.0 in the dockerhub. For latest(nightly?) containers, this can be changed to "ocata", but it might not be stable.
    docker_namespace: kolla
    kolla_base_distro: centos
    kolla_install_type: binary    
    openstack_release: 4.0.0

    # Retain the following - these are workarounds to make kolla openstack talk keystone v2
    enable_keystone_v3: 'no'
    keystone_admin_url: '{{ admin_protocol }}://{{ kolla_internal_fqdn }}:{{ keystone_admin_port }}'
    keystone_admin_user: admin
    keystone_internal_url: '{{ internal_protocol }}://{{ kolla_internal_fqdn }}:{{ keystone_public_port }}'
    keystone_public_url: '{{ public_protocol }}://{{ kolla_external_fqdn }}:{{ keystone_public_port }}'

    # Refer to https://github.com/Juniper/contrail-kolla-ansible/blob/stable/ocata/ansible/group_vars/all.yml for explanations of each variable. Following parameters might need customization

    kolla_external_vip_address: 192.168.1.50
    kolla_external_vip_interface: eth1
    kolla_internal_vip_address: 192.168.1.50
    network_interface: eth1
    neutron_plugin_agent: opencontrail
    enable_haproxy: "no"   <--- This is required if a virtual IP is not required for the kolla_internal_vip_address and you have specified an interface IP.
    rabbitmq_user: openstack

    #Override the following variables to point to the latest build of the neutron-init and compute-init containers. These containers provide the required binaries and the contrail neutron plugin and compute packages.
    neutron_opencontrail_init_image_full: "opencontrailnightly/contrail-openstack-neutron-init:master-20180131150536-centos7-ocata"
    nova_compute_opencontrail_init_image_full: "opencontrailnightly/contrail-openstack-compute-init:master-20180131150536-centos7-ocata"
```

2. Set/add the following parameters in ~/contrail-ansible/kolla-ansible/etc/kolla/globals.yml    

```
kolla_install_type: "binary"
openstack_release: "contrail_4_1_8"
docker_registry: "10.84.22.43:5000"
keystone_admin_user: admin
contrail_api_interface_address: "192.168.1.100"
enable_keystone_v3: "no"
kolla_external_vip_address: 192.168.1.100
kolla_external_vip_interface: eth0
kolla_internal_vip_address: 192.168.1.100
network_interface: eth0
neutron_plugin_agent: opencontrail
rabbitmq_user: openstack
contrail_docker_registry: 10.84.22.43:5000
enable_nova_compute: 'yes'
```

Adjust the above values.    

3. Add your hosts to the inventory    

```
cat ~/contrail-ansible/kolla-ansible/ansible/inventory/all-in-one |head -40
# These initial groups are the only groups required to be modified. The
# additional groups are for more control of the environment.
[control]
192.168.1.100       ansible_ssh_pass=contrail123
192.168.1.101       ansible_ssh_pass=contrail123
192.168.1.102       ansible_ssh_pass=contrail123

[network]
192.168.1.100       ansible_ssh_pass=contrail123
192.168.1.101       ansible_ssh_pass=contrail123
192.168.1.102       ansible_ssh_pass=contrail123

[compute]
192.168.1.100       ansible_ssh_pass=contrail123
192.168.1.101       ansible_ssh_pass=contrail123
192.168.1.102       ansible_ssh_pass=contrail123

[storage]
192.168.1.100       ansible_ssh_pass=contrail123
192.168.1.101       ansible_ssh_pass=contrail123
192.168.1.102       ansible_ssh_pass=contrail123

[monitoring]
192.168.1.100       ansible_ssh_pass=contrail123
192.168.1.101       ansible_ssh_pass=contrail123
192.168.1.102       ansible_ssh_pass=contrail123
```

Make sure that ssh from the deployment machine to the hosts works.    

4. Enable qemu instead of kvm for nested HV (optional, only required if hosts are VMs)    
```
cd ~/contrail-ansible/kolla-ansible/ansible
cat << EOF > ../etc/kolla/config/nova/nova-compute.conf
[libvirt]
virt_type=qemu
EOF
```

#### Run kolla ansible bootstrap to install kolla requirements on the host

```
cd ~/contrail-ansible/kolla-ansible/ansible
ansible-playbook -i inventory/all-in-one -e@../etc/kolla/globals.yml -e@../etc/kolla/passwords.yml -e action=bootstrap-servers kolla-host.yml
```

### Contrail preparation

#### Get contrail-ansible-deployer
```
git clone http://github.com/Juniper/contrail-ansible-deployer
```

#### Configure contrail ansible deployer

1. Add hosts to the inventory    
```
cat ~/contrail-ansible-deployer/inventory/hosts
container_hosts:
  hosts:
    192.168.1.100:
      ansible_ssh_pass: contrail123
    192.168.1.101:
      ansible_ssh_pass: contrail123
    192.168.1.102:
      ansible_ssh_pass: contrail123
```

2. Configure Contrail containers    
Set the following parameters:    
```
cat ~/contrail-ansible-deployer/inventory/group_vars/container_hosts.yml
CONTAINER_REGISTRY: michaelhenkel
contrail_configuration:
  OPENSTACK_VERSION: ocata
  LINUX_DISTR: centos7
  CONTRAIL_VERSION: 4.1.0.0-8
  CONTROLLER_NODES: 192.168.1.100,192.168.1.101,192.168.1.102
  CLOUD_ORCHESTRATOR: openstack
  AUTH_MODE: keystone
  KEYSTONE_AUTH_ADMIN_PASSWORD: c0ntrail123
  KEYSTONE_AUTH_HOST: 192.168.1.100
  RABBITMQ_PORT: 5673
roles:
  192.168.1.100:
    configdb:
    config:
    control:
    webui:
    analytics:
    analyticsdb:
    vrouter:
  192.168.1.101:
    configdb:
    config:
    control:
    webui:
    analytics:
    analyticsdb:
    vrouter:
  192.168.1.102:
    configdb:
    config:
    control:
    webui:
    analytics:
    analyticsdb:
    vrouter:
```

3. install Contrail requirements    
It is important to specify a working ntp server.    
```
ansible-playbook -e '{"CONFIGURE_VMS":true}' -e '{"CONTAINER_VM_CONFIG":{"network":{"ntpserver":"192.168.1.1"}}}' -t configure_vms -i inventory/ playbooks/deploy.yml
```

### Container deployment

#### Deploy kolla containers

```
cd ~/contrail-ansible/kolla-ansible/ansible
ansible-playbook -i inventory/all-in-one -e@../etc/kolla/globals.yml -e@../etc/kolla/passwords.yml -e action=deploy site.yml
```

#### Deploy Contrail containers

```
cd ~/contrail-ansible-deployer
ansible-playbook -e '{"CREATE_CONTAINERS":true}' -i inventory/ playbooks/deploy.yml
```
