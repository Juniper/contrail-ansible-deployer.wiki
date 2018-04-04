_**WHAT'S NEW:**_ 
There is no need to mention interface names for openstack configurations. The interface names for "network_interface" and "kolla_external_vip_interface" will be derived from CONTROL_DATA_NET_LIST.


_**NOTE:**_ If you have host-specific parameters, for example, if your interface names are different on each host, you could specify them under each role (see below). The more specific setting will take precedence. For example, if there was no "PHYSICAL_INTERFACE" setting under role "vrouter" for bms7, then it will take "eth2" from the global variable, but since there is a setting under bms7->vrouter section, it will take eno1.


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
        PHYSICAL_INTERFACE: eno1
        VROUTER_GATEWAY: 192.168.10.1
      openstack_compute:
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
  CONTROL_DATA_NET_LIST: 192.168.10.0/24
  KEYSTONE_AUTH_URL_VERSION: /v3
  IPFABRIC_SERVICE_HOST: 192.168.10.160
  # Add following line for TSN Compute Node
  TSN_NODES: 192.168.1.58
  # For EVPN VXLAN TSN
  ENCAP_PRIORITY: "VXLAN,MPLSoUDP,MPLSoGRE"
  PHYSICAL_INTERFACE: eth2
kolla_config:
  kolla_globals:
    kolla_internal_vip_address: 192.168.10.160
    kolla_external_vip_address: 192.168.1.160
    contrail_api_interface_address: 192.168.10.54
  kolla_passwords:
    keystone_admin_password: c0ntrail123
```