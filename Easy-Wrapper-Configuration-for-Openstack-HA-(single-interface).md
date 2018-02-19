```
---
common_config:
  orchestrator: openstack
  openstack_sku: ocata
  contrail_build_tag: master-20180210000007-centos7-ocata

kolla_config:
  kolla_globals:
    kolla_internal_vip_address: 192.168.1.151
    contrail_api_interface_address: 192.168.1.52
    network_interface: "eth1"
    enable_haproxy: yes
  openstack_roles:
    control:
      - 192.168.1.51 ansible_ssh_pass=c0ntrail123
      - 192.168.1.52 ansible_ssh_pass=c0ntrail123
      - 192.168.1.53 ansible_ssh_pass=c0ntrail123
    network:
      - 192.168.1.51 ansible_ssh_pass=c0ntrail123
      - 192.168.1.52 ansible_ssh_pass=c0ntrail123
      - 192.168.1.53 ansible_ssh_pass=c0ntrail123
    compute:
      - 192.168.1.55 ansible_ssh_pass=c0ntrail123
      - 192.168.1.54 ansible_ssh_pass=c0ntrail123
    storage:
      - 192.168.1.51 ansible_ssh_pass=c0ntrail123
      - 192.168.1.52 ansible_ssh_pass=c0ntrail123
      - 192.168.1.53 ansible_ssh_pass=c0ntrail123
    monitoring:
      - 192.168.1.51 ansible_ssh_pass=c0ntrail123
      - 192.168.1.52 ansible_ssh_pass=c0ntrail123
      - 192.168.1.53 ansible_ssh_pass=c0ntrail123
    deployment:
      - 192.168.1.51 ansible_ssh_pass=c0ntrail123
      - 192.168.1.52 ansible_ssh_pass=c0ntrail123
      - 192.168.1.53 ansible_ssh_pass=c0ntrail123

contrail_config:
  hosts:
    - 192.168.1.51 ansible_ssh_pass=c0ntrail123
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
      192.168.1.51:
        - config_database
        - config
        - control
        - webui
        - analytics
        - analytics_database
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
        - vrouter
      192.168.1.55:
        - vrouter
```