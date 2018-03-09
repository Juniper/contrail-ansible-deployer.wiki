## Requirements

The example setup consists of a single bare metal server with KVM. After deployment with the instructions in its page, the server ends up running three base VMs:

- 1 controller VM, with the following functions: Contrail controller, Openstack controller, and Kubernetes master.
- 2 compute VMs, each of which has the following functions: Contrail vRouter, Openstack compute, and Kubernetes node.

You don't need to create the VMs. Instead, the deployment scripts will do it for you.

Each VM has the following resources:

`vcpu: 4`
`vram: 16000`
`vdisk: 100G`

**NOTE**: This is just an example deployment for simple test purposes. It is NOT a sizing recommendation. VMs with more resources result in a faster deployment.

A similar procedure exists for a setup where functions run directly on BMS, or on public cloud infrastructure (AWS, GCP, Azure). The corresponding examples will be added.

## Preparing the BMS

The server is installed with Centos 7.4. Here are some preparation steps:

```
yum install -y epel-release
yum install -y python-urllib3 libguestfs-tools libvirt-python virt-install libvirt git ansible python-pip
service libvirtd start
```

Next, clone the contrail-ansible-deployer repo and populate the configuration:

```
git clone https://github.com/Juniper/contrail-ansible-deployer
cd contrail-ansible-deployer
> config/instances.yaml
vi config/instances.yaml
```

Here is an instances.yaml example for a server with one NIC, whose IP address is 10.87.64.25:

```
provider_config:
  kvm:
    image: CentOS-7-x86_64-GenericCloud-1710.qcow2.xz
    image_url: https://cloud.centos.org/centos/7/images/
    ssh_pwd: c0ntrail123
    ssh_user: root
    ssh_public_key:
    ssh_private_key:
    vcpu: 4
    vram: 16000
    vdisk: 100G
    subnet_prefix: 192.168.122.0
    subnet_netmask: 255.255.255.0
    gateway: 192.168.122.1
    nameserver: 10.84.5.100
    ntpserver: 192.168.122.1
    domainsuffix: local
instances:
  kvm1:
    provider: kvm
    host: 10.87.64.23
    bridge: default
    ip: 192.168.122.100
    roles:
        config_database:
        config:
        control:
        analytics_database:
        analytics:
        webui:
        k8s_master:
        openstack_control:
        openstack_network:
        openstack_storage:
        openstack_monitoring:
  kvm2:
    provider: kvm
    host: 10.87.64.23
    bridge: default
    ip: 192.168.122.101
    roles:
        vrouter:
        openstack_compute:
        k8s_node:
  kvm3:
    provider: kvm
    host: 10.87.64.23
    bridge: default
    ip: 192.168.122.102
    roles:
        vrouter:
        openstack_compute:
        k8s_node:
contrail_configuration:
  CONTAINER_REGISTRY: opencontrailnightly
  CONTRAIL_VERSION: latest
  CLOUD_ORCHESTRATOR: openstack
  RABBITMQ_NODE_PORT: 5673
  AUTH_MODE: keystone
  KEYSTONE_AUTH_HOST: 192.168.122.100
  KEYSTONE_AUTH_URL_VERSION: /v3

kolla_config:
  customize:
    nova.conf: |
      [libvirt]
      virt_type=qemu
      cpu_mode=none
  kolla_globals:
    network_interface: eth0
    kolla_internal_vip_address: 192.168.122.100
    contrail_api_interface_address: 192.168.122.100
    enable_haproxy: no
  kolla_passwords:
    keystone_admin_password: c0ntrail123
```

## Deploying the Cluster

Before starting the deployment, make sure you have this fix: https://review.opencontrail.org/#/c/40460/

The deployment takes just three steps:

```
ansible-playbook -i inventory/ playbooks/provision_instances.yaml
ansible-playbook -i inventory/ playbooks/configure_instances.yaml
ansible-playbook -i inventory/ -e orchestrator=openstack playbooks/install_contrail.yaml
```
***TIP***: Empty the /rooot/.ssh/known_hosts if you need to redeploy.

## Launching & Interconnecting Tenant PODs and VMs

The deployment takes just three steps:




