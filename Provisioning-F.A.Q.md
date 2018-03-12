1. Seeing error below:
   ```
   [root@a6s14 contrail-ansible-deployer]# ansible-playbook -i inventory/ -e orchestrator=vcenter  playbooks/install_contrail.yml
   ...
   ...
   ERROR! Unable to retrieve file contents
   Could not find or access '/root/contrail-kolla-ansible/ansible/kolla-host.yml'
   [root@a6s14 contrail-ansible-deployer]# 
   ```

   **Resolution:** Please run the command below first before running the install_contrail play
   ```
   ansible-playbook -i inventory/ playbooks/configure_instances.yml
   ```

2. Seeing error below:
   ```
   TASK [memcached : Copying over config.json files for services] *******************************************************************************************************************************
   task path: /root/contrail-kolla-ansible/ansible/roles/memcached/tasks/config.yml:10
   failed: [192.168.122.84] (item=memcached) => {
       "changed": false,
       "item": "memcached",
       "msg": "AnsibleUndefinedVariable: {{ hostvars[inventory_hostname]['ansible_' + api_interface]['ipv4']['address'] if orchestration_engine == 'ANSIBLE' else '0.0.0.0' }}: 'dict object' has no attribute 'ipv4'"
   }
   ```

   **Resolution:** Check if you have specified the right values for "network_interface" under "kolla_globals" section in your instances.yaml file. This interface must have an IP address.

3. How to specify host specific parameters (for example, the interface names are different for the different servers in the cluster)?

   **Resolution:** Check [the example here](https://github.com/Juniper/contrail-ansible-deployer/wiki/Configuration-Sample-for-Multi-Node-Openstack-HA-and-Contrail-(multi-interface)).

4. Containers are not accessible (pulled) from private registry given as "CONTAINER_REGISTRY".

  **Resolution:** Check that "REGISTRY_PRIVATE_INSECURE" is set to True. Example here:
  [Sample instances.yaml](https://github.com/Juniper/contrail-ansible-deployer/wiki/Contrail-with-Kolla-Ocata#13-configure-necessary-parameters-configinstancesyaml-under-appropriate-parameters)