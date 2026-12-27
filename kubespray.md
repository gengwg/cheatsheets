The inventory builder is gone since kubespray v2.27.0. On newer versions, copy `inventory/sample` to `inventory/prod-cluster`, put the node IPs in `inventory/prod-cluster/inventory.ini` by hand, and pass that file to `ansible-playbook -i`.

You are creating a Kubernetes cluster with kubespray for the first time.
Copy the sample inventory to a new folder called prod-cluster. Run the inventory builder against prod-cluster. Run ansible-playbook against inventory/prod-cluster/hosts.yaml.

You wish to create a three-node Kubernetes cluster in Google Cloud Platform with kubespray. The nodes were created with Terraform. The nodes can only communicate with each other within their private network.
Retrieve the internal IP addresses of the three nodes. Run the inventory builder with these IP addresses.

Kops provisions the cloud machines and manages the cluster itself, on the clouds it supports. Kubespray uses Ansible to set up Kubernetes on machines you already have, on bare metal or most clouds.
