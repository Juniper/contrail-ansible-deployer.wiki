_**NOTE:**_ If you have host-specific parameters, for example, if your interface names are different on each host, you could specify them under each role (see below). The more specific setting will take precedence. For example, if there was no "network_interface" setting under role "openstack" for bms1, then it will take "eth2" from the global variable, but since there is a setting under bms1->openstack section, it will take eno1.

_**Known Issues:**_
  
[Bug #1756102](https://review.opencontrail.org/#/c/40710/) - You can manually patch the changes into the contrail-ansible-deployer code until this change is merged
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
        network_interface: eno1
  bms2:
    provider: bms
    ip: 192.168.1.52
    roles:
      openstack:
        network_interface: bond0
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
        PHYSICAL_INTERFACE: eno1
      openstack_compute:
        network_interface: eno1
  bms8:
    provider: bms
    ip: 192.168.1.58
    roles:
      vrouter:
        # Add following line for TSN Compute Node
        TSN_EVPN_MODE: True
      openstack_compute:
contrail_configuration:
  CLOUD_ORCHESTRATOR: openstack
  CONTROLLER_NODES: 192.168.10.54,192.168.10.55,192.168.10.56
  KEYSTONE_AUTH_HOST: 192.168.10.160
  KEYSTONE_AUTH_ADMIN_PASSWORD: c0ntrail123
  KEYSTONE_AUTH_URL_VERSION: /v3
  IPFABRIC_SERVICE_IP: 192.168.10.160
  # Add following line for TSN Compute Node
  TSN_NODES: 192.168.1.58
  # For EVPN VXLAN TSN
  ENCAP_PRIORITY: "VXLAN,MPLSoUDP,MPLSoGRE"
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