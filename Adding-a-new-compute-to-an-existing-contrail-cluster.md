For the sake of this exercise, assume that a contrail cluster has been successfully provisioned using the instances.yaml given below and following the steps given [in this Wiki](https://github.com/Juniper/contrail-ansible-deployer/wiki/Contrail-with-Kolla-Ocata).

```
provider_config:                                                                                
  bms:
    ssh_pwd: c0ntrail123
    ssh_user: root
    ntpserver: 10.84.5.100
    domainsuffix: local
instances:
  srvr1:
    provider: bms
    ip: 192.168.1.51
    roles:
      config_database:
      config:
      control:
      analytics_database:
      analytics:
      webui:
      openstack:
  srvr2:
    provider: bms
    ip: 192.168.1.52
    roles:
      config_database:
      config:
      control:
      analytics_database:
      analytics:
      webui:
      openstack:
  srvr3:
    provider: bms
    ip: 192.168.1.53
    roles:
      config_database:
      config:
      control:
      analytics_database:
      analytics:
      webui:
      openstack:
  srvr4:                                                       
    provider: bms
    ip: 192.168.1.54
    roles:
      vrouter:
      openstack_compute:
global_configuration:
  CONTAINER_REGISTRY: hub.juniper.net/contrail
  CONTAINER_REGISTRY_USERNAME: JNPR-Customer200
  CONTAINER_REGISTRY_PASSWORD: FSg0vLW^7oM#GZy8Ju*f
contrail_configuration:
  CONTRAIL_VERSION: 5.0.0-0.40-ocata
  CONTROL_DATA_NET_LIST: 192.168.10.0/24
  RABBITMQ_NODE_PORT: 5673
  VROUTER_GATEWAY: 192.168.10.1
  IPFABRIC_SERVICE_HOST: 192.168.10.150
  KEYSTONE_AUTH_URL_VERSION: /v3
kolla_config:
  kolla_globals:
    kolla_internal_vip_address: 192.168.10.150
    kolla_external_vip_address: 192.168.1.150
```

Now, we will try to add a new compute named `srvr5`. In order to do that edit the instances.yaml so that all the existing servers are commented out and only the new server `srvr5` is left uncommented in the instances section:

```
provider_config:                                                                                 [3/6061]
  bms:
    ssh_pwd: c0ntrail123
    ssh_user: root
    ntpserver: 10.84.5.100
    domainsuffix: local
instances:
#  srvr1:
#    provider: bms
#    ip: 192.168.1.51
#    roles:
#      config_database:
#      config:
#      control:
#      analytics_database:
#      analytics:
#      webui:
#      openstack:
#  srvr2:
#    provider: bms
#    ip: 192.168.1.52
#    roles:
#      config_database:
#      config:
#      control:
#      analytics_database:
#      analytics:
#      webui:
#      openstack:
#  srvr3:
#    provider: bms
#    ip: 192.168.1.53
#    roles:
#      config_database:
#      config:
#      control:
#      analytics_database:
#      analytics:
#      webui:
#      openstack:
#  srvr4:                                                       
#    provider: bms
#    ip: 192.168.1.54
#    roles:
#      vrouter:
#      openstack_compute:
  srvr5:                                                       
    provider: bms
    ip: 192.168.1.55
    roles:
      vrouter:
      openstack_compute:
global_configuration:
  CONTAINER_REGISTRY: hub.juniper.net/contrail
  CONTAINER_REGISTRY_USERNAME: JNPR-Customer200
  CONTAINER_REGISTRY_PASSWORD: FSg0vLW^7oM#GZy8Ju*f
contrail_configuration:
  CONTRAIL_VERSION: 5.0.0-0.40-ocata
  CONTROL_DATA_NET_LIST: 192.168.10.0/24
  RABBITMQ_NODE_PORT: 5673
  VROUTER_GATEWAY: 192.168.10.1
  IPFABRIC_SERVICE_HOST: 192.168.10.150
  KEYSTONE_AUTH_URL_VERSION: /v3
kolla_config:
  kolla_globals:
    kolla_internal_vip_address: 192.168.10.150
    kolla_external_vip_address: 192.168.1.150
```

With this new instances.yaml, run the `configure_instances.yml` playbook as below:

```
ansible-playbook -i inventory/ playbooks/configure_instances.yml 
```

This will now install the necessary software and prepare the new node for running the relevant containers

Now edit the instances.yaml such that everything except the existing compute (`srvr4`) is now uncommented. Like so:

```
provider_config:                                                                                
  bms:
    ssh_pwd: c0ntrail123
    ssh_user: root
    ntpserver: 10.84.5.100
    domainsuffix: local
instances:
  srvr1:
    provider: bms
    ip: 192.168.1.51
    roles:
      config_database:
      config:
      control:
      analytics_database:
      analytics:
      webui:
      openstack:
  srvr2:
    provider: bms
    ip: 192.168.1.52
    roles:
      config_database:
      config:
      control:
      analytics_database:
      analytics:
      webui:
      openstack:
  srvr3:
    provider: bms
    ip: 192.168.1.53
    roles:
      config_database:
      config:
      control:
      analytics_database:
      analytics:
      webui:
      openstack:
#  srvr4:                                                       
#    provider: bms
#    ip: 192.168.1.54
#    roles:
#      vrouter:
#      openstack_compute:
  srvr5:
    ip: 192.168.1.55
    roles:
      vrouter:
      openstack_compute:
global_configuration:
  CONTAINER_REGISTRY: hub.juniper.net/contrail
  CONTAINER_REGISTRY_USERNAME: JNPR-Customer200
  CONTAINER_REGISTRY_PASSWORD: FSg0vLW^7oM#GZy8Ju*f
contrail_configuration:
  CONTRAIL_VERSION: 5.0.0-0.40-ocata
  CONTROL_DATA_NET_LIST: 192.168.10.0/24
  RABBITMQ_NODE_PORT: 5673
  VROUTER_GATEWAY: 192.168.10.1
  IPFABRIC_SERVICE_HOST: 192.168.10.150
  KEYSTONE_AUTH_URL_VERSION: /v3
kolla_config:
  kolla_globals:
    kolla_internal_vip_address: 192.168.10.150
    kolla_external_vip_address: 192.168.1.150
```

Now the `install_contrail.yml` playbook can now be run with one new argument:

```
ansible-playbook  -i inventory/ -e orchestrator=openstack --tags nova playbooks/install_contrail.yml
```

The `--tags nova` option tells the kolla playbooks to run only the nova role so that the other containers are more or less undisturbed. This is very important because if this option is omitted (especially when multiple open stack nodes are running with HA), the mariadb galera cluster will go out of sync and will never converge. The only option in that case is to destroy the whole openstack cluster.