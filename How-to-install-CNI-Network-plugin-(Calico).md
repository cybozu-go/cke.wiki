CNI is enabled in a kubernetes cluster CKE deployed.
CKE **does not** install CNI plugins, you should install some CNI plugin manually.

This page describes how to install CNI plugin by taking Calico as an example.

Supported version: 
* CKE: v0.8
* [Calico](https://www.projectcalico.org): v3.2

## Prepare cluster.yml
Prepare a [Cluster Configuration](https://github.com/cybozu-go/cke/blob/master/docs/cluster.md) file.

Add the following option to your cluster configuration file.

```yaml
options:
  kubelet:
    extra_binds:
      - source: /var/lib/calico
        destination: /var/lib/calico
```

## Launch CKE
Launch CKE and set your cluster configuration.

Wait for Kubernetes deployment to complete.

## Prepare Calico manifest files
Downloads `rbac.yaml` and `calico.yaml` from the following page.

[https://docs.projectcalico.org/v3.2/getting-started/kubernetes/](https://docs.projectcalico.org/v3.2/getting-started/kubernetes/)

Change `calico-config` in `calico.yaml` as following.

```yaml
data:
  etcd_endpoints: "https://cke-etcd.kube-system.svc:2379"
  etcd_ca: "/calico-secrets/etcd-ca"
  etcd_cert: "/calico-secrets/etcd-cert"
  etcd_key: "/calico-secrets/etcd-key"
```

Remove `calico-etcd-secrets` resource in `calico.yaml`.

## Issue etcd certificates by CKE

Issue etcd certificate files by `ckecli` command.

```console
$ ckecli etcd user-add calico /
$ ckecli etcd issue -output=file calico
```

Rename generated files as following.

```console
$ mv calico-xxxxxxxxxxxxxxxx.ca etcd-ca
$ mv calico-xxxxxxxxxxxxxxxx.crt etcd-cert
$ mv calico-xxxxxxxxxxxxxxxx.key etcd-key
```

Create a secret resource to kubernetes cluster using generated certificate files.

```console
$ kubectl create secret generic calico-etcd-secrets --from-file=./etcd-ca --from-file=./etcd-key --from-file=./etcd-cert -n kube-system
```

## Deploy Calico

Deploy Calico pods on kubernetes cluster.

```console
$ kubectl create -f rbac.yaml
$ kubectl create -f calico.yaml
```

Calico pods will be running.

```console
$ /data/kubectl get pods -n kube-system     
NAME                                      READY     STATUS    RESTARTS   AGE
calico-kube-controllers-d87c4bdc6-kjxrf   1/1       Running   0          54s
calico-node-7x5zn                         2/2       Running   0          54s
calico-node-cmmzg                         2/2       Running   0          54s
calico-node-fj6qc                         2/2       Running   0          54s
calico-node-fxm4x                         2/2       Running   0          54s
calico-node-xfmzm                         2/2       Running   0          54s
calico-node-zkmc6                         2/2       Running   0          54s
```
