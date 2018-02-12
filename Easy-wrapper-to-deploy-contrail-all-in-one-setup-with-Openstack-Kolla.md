Deploy Kolla containers using contrail-kolla-ansible and contrail containers using contrail-ansible-deployer
```
1. Setup base host
2. Deploy Contrail and Kolla-Ocata containers
```

# 1. Setup base host

The steps given below assume a **Centos 7.4** base host

```
yum -y install git
ssh-keygen
```

Copy the contents of /root/.ssh/id_rsa.pub file and put it in /root/.ssh/authorized_keys

Login as root to make sure passwordless access works for root login

```
git clone https://github.com/ramprackash/contrail-ansible-deployer.git
```

# 2. Deploy Contrail and Kolla-Ocata containers
  ```
    cd contrail-ansible-deployer/easy_wrapper
    ./provision_contrail.sh
  ```
  

