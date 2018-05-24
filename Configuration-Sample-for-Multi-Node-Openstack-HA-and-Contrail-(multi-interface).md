_**WHAT'S NEW:**_

CONTROL_DATA_NET_LIST has been deprecated.

kolla-ansible has parameter `network_interface`. It can be set in the global kolla section or individually for instance. For now, OPENSTACK_NODES can be set to the IP address list where Openstack services are desired on. The interface names for "network_interface" will be derived from this list. The OPENSTACK_NODES is a transitional parameter and it's better to use network_interface. This page will be fixed with changes in the code.


_**NOTE:**_ If you have host-specific parameters, for example, if your interface names are different on each host, you could specify them under each role (see below). The more specific setting will take precedence. For example, if there was no "PHYSICAL_INTERFACE" setting under role "vrouter" for bms7, then it will take "eth2" from the global variable, but since there is a setting under bms7->vrouter section, it will take eno1.


```

provider_config:
  bms:
    ssh_pwd: <Pwd>
    ssh_user: root
    ntpserver: <NTP Server>
    domainsuffix: local
instances:
  bms1:
    provider: bms
    ip: 10.0.0.1
    roles:
      openstack:
  bms2:
    provider: bms
    ip: 10.0.0.2
    roles:
      openstack:
  bms3:
    provider: bms
    ip: 10.0.0.3
    roles:
      openstack:
  bms4:
    provider: bms
    ip: 10.0.0.4
    roles:
      config_database:
      config:
      control:
      analytics_database:
      analytics:
      webui:
  bms5:
    provider: bms
    ip: 10.0.0.5
    roles:
      config_database:
      config:
      control:
      analytics_database:
      analytics:
      webui:
  bms6:
    provider: bms
    ip: 10.0.0.6
    roles:
      config_database:
      config:
      control:
      analytics_database:
      analytics:
      webui:
  bms7:
    provider: bms
    ip: 10.0.0.7
    roles:
      openstack_compute:
      vrouter:
        # This should be the gateway on the Ctrl-data Network.
        VROUTER_GATEWAY: 192.168.10.1
  bms8:
    provider: bms
    ip: 10.0.0.8
    roles:
      vrouter:
        # Add following line for TSN Compute Node
        TSN_EVPN_MODE: True
contrail_configuration:
  CLOUD_ORCHESTRATOR: openstack
  # Use this to specify the IP addresses on each contrail node where Contrail services are to be hosted.
  # In this instance, all contrail services will run on the control-data subnet (192.168.10.0/24)
  CONTROLLER_NODES: 192.168.10.4,192.168.10.5,192.168.10.6

  # Use this to specify the IP addresses on each openStack node where openstack services are to be hosted.
  OPENSTACK_NODES: 192.168.10.1,192.168.10.2,192.168.10.3

  KEYSTONE_AUTH_URL_VERSION: /v3
  # Add following line for TSN Compute Node
  TSN_NODES: 192.168.10.8
  # For EVPN VXLAN TSN
  ENCAP_PRIORITY: "VXLAN,MPLSoUDP,MPLSoGRE"
  VROUTER_GATEWAY: 192.168.10.1

kolla_config:
  kolla_globals:
    # Virtual IP where Openstack services are accessible (haproxy/keepalived will be used on this IP)
    kolla_internal_vip_address: 192.168.10.100
    # Virtual IP where openstack services are accessible on the Management subnet.
    kolla_external_vip_address: 10.0.0.100
    # IP where Contrail API server is running on
    contrail_api_interface_address: 192.168.10.4
  kolla_passwords:
    keystone_admin_password: <Keystone Admin Password>
```