_**Known Issues:**_
  
[Bug #1756102](https://review.opencontrail.org/#/c/40710/) - You can manually patch the changes into the contrail-ansible-deployer code until this change is merged

```
provider_config:
  bms:
    ssh_pwd: <password>
    ssh_user: root
    ntpserver: <NTP Server IP>
    domainsuffix: local
instances:
  centos1:
    provider: bms
    ip: <Centos1 IP>
    roles:
      openstack:
  centos2:
    provider: bms
    ip: <Centos1 IP>
    roles:
      openstack:
  centos3:
    provider: bms
    ip: <Centos1 IP>
    roles:
      openstack:
  centos4:                                                       
    provider: bms
    ip: <Centos1 IP>
    roles:
      config_database:
      config:
      control:
      analytics_database:
      analytics:
      webui:
  centos5:
    provider: bms
    ip: <Centos1 IP>
    roles:
      config_database:
      config:
      control:
      analytics_database:
      analytics:
      webui:
  centos6:
    provider: bms
    ip: <Centos1 IP>
    roles:
      config_database:
      config:
      control:
      analytics_database:
      analytics:
      webui:
  centos7:
    provider: bms
    ip: <Centos1 IP>
    roles:
      vrouter:
      openstack_compute:
  centos8:
    provider: bms
    ip: <Centos1 IP>
    roles:
      vrouter:
      openstack_compute:
contrail_configuration:
  CONTRAIL_VERSION: <Build number>
  CONTROLLER_NODES: <Controller Node IP list>
  CLOUD_ORCHESTRATOR: openstack
  RABBITMQ_NODE_PORT: 5673
  VROUTER_GATEWAY: <Gateway IP>
  PHYSICAL_INTERFACE: <Interface name>
  IPFABRIC_SERVICE_HOST: <Service Host IP>
  KEYSTONE_AUTH_HOST: <Keystone Node IP>
  KEYSTONE_AUTH_URL_VERSION: /v3
kolla_config:
  kolla_globals:
    kolla_internal_vip_address: <Internal VIP IP>
    contrail_api_interface_address: <Contrail API IP>
    network_interface: <Interface name>
    enable_haproxy: "yes"
  kolla_passwords:
    keystone_admin_password: <Keystone Admin Password>

```