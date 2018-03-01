```
provider_config:
  bms:
    ssh_pwd: c0ntrail123
    ssh_user: root
    ntpserver: 10.84.5.100
    domainsuffix: local
instances:
  centos1:
    provider: bms
    ip: 192.168.1.51
    roles:
      openstack_control:
      openstack_network:
      openstack_storage:
      openstack_monitoring:
  centos2:
    provider: bms
    ip: 192.168.1.52
    roles:
      openstack_control:
      openstack_network:
      openstack_storage:
      openstack_monitoring:
  centos3:
    provider: bms
    ip: 192.168.1.53
    roles:
      openstack_control:
      openstack_network:
      openstack_storage:
      openstack_monitoring:
  centos4:                                                       
    provider: bms
    ip: 192.168.1.54
    roles:
      config_database:
      config:
      control:
      analytics_database:
      analytics:
      webui:
  centos5:
    provider: bms
    ip: 192.168.1.55
    roles:
      config_database:
      config:
      control:
      analytics_database:
      analytics:
      webui:
  centos6:
    provider: bms
    ip: 192.168.1.56
    roles:
      config_database:
      config:
      control:
      analytics_database:
      analytics:
      webui:
  centos7:
    provider: bms
    ip: 192.168.1.57
    roles:
      vrouter:
  centos8:
    provider: bms
    ip: 192.168.1.58
    roles:
      vrouter:
contrail_configuration:
  CONTRAIL_VERSION: master-centos7-ocata-bld-3
  CONTROLLER_NODES: 192.168.1.54,192.168.1.55,192.168.1.56
  CLOUD_ORCHESTRATOR: openstack
  RABBITMQ_NODE_PORT: 5673
  VROUTER_GATEWAY: 192.168.10.1
  PHYSICAL_INTERFACE: eth2
  IPFABRIC_SERVICE_IP: 192.168.10.160
  KEYSTONE_AUTH_ADMIN_PASSWORD: c0ntrail123
  KEYSTONE_AUTH_HOST: 192.168.1.160
  KEYSTONE_AUTH_URL_VERSION: /v3
kolla_config:
  kolla_globals:
    kolla_internal_vip_address: 192.168.1.160
    contrail_api_interface_address: 192.168.1.54
    network_interface: "eth1"
    enable_haproxy: "yes"

```