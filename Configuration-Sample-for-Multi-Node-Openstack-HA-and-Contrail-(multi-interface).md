For this config to work, the following two reviews need to be merged or make sure these changes are patched into the contrail-ansible-deployer code:
* [Review #40179](https://review.opencontrail.org/#/c/40179/)
* [Review #40187](https://review.opencontrail.org/#/c/40187/)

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
      openstack:
  bms2:
    provider: bms
    ip: 192.168.1.52
    roles:
      openstack:
  bms3:
    provider: bms
    ip: 192.168.1.53
    roles:
      openstack:
  bms4:
    provider: bms
    ip: 192.168.1.54
    roles:
      config_database:
      config:
      control:
      analytics_database:
      analytics:
      webui:
  bms5:
    provider: bms
    ip: 192.168.1.55
    roles:
      config_database:
      config:
      control:
      analytics_database:
      analytics:
      webui:
  bms6:
    provider: bms
    ip: 192.168.1.56
    roles:
      config_database:
      config:
      control:
      analytics_database:
      analytics:
      webui:
  bms7:
    provider: bms
    ip: 192.168.1.57
    roles:
      vrouter:
  bms8:
    provider: bms
    ip: 192.168.1.58
    roles:
      vrouter:
contrail_configuration:
  CLOUD_ORCHESTRATOR: openstack
  CONTROLLER_NODES: 192.168.10.54,192.168.10.55,192.168.10.56
  KEYSTONE_AUTH_HOST: 192.168.10.160
  KEYSTONE_AUTH_ADMIN_PASSWORD: c0ntrail123
  KEYSTONE_AUTH_URL_VERSION: /v3
  IPFABRIC_SERVICE_IP: 192.168.10.160
  VROUTER_GATEWAY: 192.168.10.1
  PHYSICAL_INTERFACE: eth2
kolla_config:
  kolla_globals:
    kolla_internal_vip_address: 192.168.10.160
    kolla_external_vip_address: 192.168.1.160
    contrail_api_interface_address: 192.168.10.54
    network_interface: "eth2"
    kolla_external_vip_interface: "eth1"
    enable_haproxy: "yes"
```