1. Seeing error below:
   ```
   [root@a6s14 contrail-ansible-deployer]# ansible-playbook -i inventory/ -e orchestrator=vcenter  playbooks/install_contrail.yml
   ...
   ...
   ERROR! Unable to retrieve file contents
   Could not find or access '/root/contrail-kolla-ansible/ansible/kolla-host.yml'
   [root@a6s14 contrail-ansible-deployer]# 
   ```

   **Resolution:** Please run the below command first before running the install_contrail play
   ```
   ansible-playbook -i inventory/ playbooks/configure_instances.yml
   ```

   