### Kubectl timeout

```
$ kubectl config get-contexts
CURRENT   NAME                                    CLUSTER                                 AUTHINFO                                NAMESPACE
*         gke_my-project_us-central1_my-cluster   gke_my-project_us-central1_my-cluster   gke_my-project_us-central1_my-cluster   
$ kgp
^C
$ k cluster-info

To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
Unable to connect to the server: dial tcp 192.0.2.10:443: i/o timeout
```

===>

Make sure cluster is running:

```
$ gcloud container clusters describe my-cluster \
  --region us-central1 \
  --project my-project \
  --format="value(status)"
RUNNING
```

If it's running, refresh kubectl Credentials:


```
$ gcloud container clusters get-credentials my-cluster \
  --region us-central1 \
  --project my-project
Fetching cluster endpoint and auth data.
kubeconfig entry generated for my-cluster.
```

Confirm it's working:

```
$ k cluster-info
Kubernetes control plane is running at https://192.0.2.10
GLBCDefaultBackend is running at https://192.0.2.10/api/v1/namespaces/kube-system/services/default-http-backend:http/proxy
KubeDNS is running at https://192.0.2.10/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
Metrics-server is running at https://192.0.2.10/api/v1/namespaces/kube-system/services/https:metrics-server:/proxy

To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
$ kgn
NAME                                        STATUS   ROLES    AGE   VERSION
gke-my-cluster-default-pool-02f37428-xsfk   Ready    <none>   10m   v1.32.2-gke.1297002
gke-my-cluster-default-pool-5bb78c2d-64kn   Ready    <none>   10m   v1.32.2-gke.1297002
gke-my-cluster-default-pool-9aa736db-n0dn   Ready    <none>   10m   v1.32.2-gke.1297002
```
