## Requirements

The example setup consists of a single bare metal server with KVM. After deployment with the instructions in its page, the server ends up running three base VMs:

- 1 controller VM, with the following functions: Contrail controller, Openstack controller, and Kubernetes master.
- 2 compute VMs, each of which has the following functions: Contrail vRouter, Openstack compute, and Kubernetes node.

Each VM has the following resources:

`vcpu: 4`
`vram: 16000`
`vdisk: 100G`

**NOTE**: This is just an example deployment for simple test purposes. It is NOT a sizing recommendation. VMs with more resources result in a faster deployment.

A similar procedure exists for a setup where functions run directly on BMS, or on public cloud infrastructure (AWS, GCP, Azure). The corresponding examples will be added.

## Preparing the BMS

The server is installed with Centos 7.4, and the following packages:

```
yum install -y epel-release
yum install -y python-urllib3 libguestfs-tools libvirt-python virt-install libvirt git ansible python-pip
service libvirtd start
```