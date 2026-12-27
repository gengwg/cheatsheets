## New cluster

kubespray installs Kubernetes on machines that already exist, so create them first (Terraform, a cloud console, bare metal).

```
cp -r inventory/sample inventory/prod-cluster
vim inventory/prod-cluster/inventory.ini
ansible-playbook -i inventory/prod-cluster/inventory.ini cluster.yml -b -v
```

Three nodes that are control plane, etcd and worker at once:

```ini
[kube_control_plane]
node1 ansible_host=10.0.0.11 ip=10.0.0.11 etcd_member_name=etcd1
node2 ansible_host=10.0.0.12 ip=10.0.0.12 etcd_member_name=etcd2
node3 ansible_host=10.0.0.13 ip=10.0.0.13 etcd_member_name=etcd3

[etcd:children]
kube_control_plane

[kube_node]
node1
node2
node3
```

- `ansible_host` is the address Ansible connects to over SSH.
- `ip` is the address Kubernetes services bind to. Use the internal one when nodes reach each other only over a private network.

### v2.26.0 and older

These can generate the inventory from a list of IPs. The script (`contrib/inventory_builder`) is gone since v2.27.0.

```
declare -a IPS=(10.0.0.11 10.0.0.12 10.0.0.13)
CONFIG_FILE=inventory/prod-cluster/hosts.yml python3 contrib/inventory_builder/inventory.py ${IPS[@]}
ansible-playbook -i inventory/prod-cluster/hosts.yml cluster.yml -b -v
```

## kubespray or kops

Kops provisions the cloud machines and manages the cluster itself, on the clouds it supports. Kubespray uses Ansible to set up Kubernetes on machines you already have, on bare metal or most clouds.
