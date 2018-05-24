**Terminology:**

* Control/Data network (CTRL/DATA) - network for data traffic of workload and for control traffic between compute nodes and control services.
* API network - network where API services are listening on.
* Management network (MGMT) - network for accessing instances.

Later, **API** will be used for describing MGMT and API networks.

**Example:**
```
instances:
  server1:
    provider: bms
    # here is MGMT IP
    ip: 10.0.0.1
contrail_configuration:
  # here is API IP
  CONTROLLER_NODES: 10.0.0.1
  # here is CTRL/DATA IP
  CONTROL_NODES: 192.168.0.1
```

For multi-interface setup it's very important to specify CONTROL_NODES list.

**Known issues:**

Due to constraints in contrail-ansible-deployer in most cases API and MGMT network should be the same network.
This restriction comes from creation of /etc/hosts. This file is created from IP-s that is specified in instances dictionary. But services try to do reverse-DNS requests with API IP-s and fails. If DNS is configured correctly in your deployment then different network for API and MGMT can be used.

