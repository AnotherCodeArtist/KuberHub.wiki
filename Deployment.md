# Deployment

## NFS

Sources:

<https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/>
<https://github.com/kubernetes-incubator/external-storage/tree/master/nfs-client>
<https://kubernetes.io/docs/tasks/administer-cluster/change-default-storage-class/>

On the master node nfs must be installed:

```bash
apt-get install nfs-kernel-server
```

On the other two nodes the following must be installed:

```bash
apt-get install nfs-common
```

### Shares

We need two shares: __/home/kuberhub/nfs/users__ and __/home/kuberhub/nfs/nbgrader__.

The user share will be used to persist the different users data and the nbgrader share will be used to distribute course and assignment files created with the nbgrader.

The [/etc/exports](https://github.com/AnotherCodeArtist/KuberHub/blob/master/etc/exports) file must be adopted to contain the exported paths:

### Storage Class

When a single user notebook is started, JupyterHub automatically creates a PVC for the user if it does not exist yet. However, it does __not__ create a Persistent Volume. Therefore, we create a storage class which automatically creates a PV if needed.

At first, the __DefaultStorageClass__ must be enabled in __/etc/kubernetes/manifests/kube-apiserver.yaml__:

```bash
spec:
  containers:
  - command:
    - kube-apiserver
    - --enable-admission-plugins=NodeRestriction,DefaultStorageClass # add 'DefaultStorageClass' if not present
```

The __NFS-Client Provisioner__ takes some information (IP-address of the NFS server and the NFS path) and creates a storage class.
It is installed on the master node using Helm:

```bash
helm install stable/nfs-client-provisioner --set nfs.server=10.15.198.235 --set nfs.path=/home/kuberhub/nfs/users --set storageClass.defaultClass=true
```

### JupyterHub Database PV

Now we need a Persistent Volume which is mounted by JupyterHub to persist the database of the hub. The PVC is created by the hub, so there is no need to take care of it. 

To create the PV, the file [nfs-pv.yml](https://github.com/AnotherCodeArtist/KuberHub/blob/master/nfs-pv.yml) is used:

```bash
kubectl apply -f nfs-pv.yml
```

## Nbgrader

For the nbgrader to work appropriately, we need a nbgrader share. Therefore, we use a [PV](https://github.com/AnotherCodeArtist/KuberHub/blob/master/nbgrader-pv.yml) and [PVC](https://github.com/AnotherCodeArtist/KuberHub/blob/master/nbgrader-claim.yml): 

```bash
kubectl apply -f nbgrader-pv.yml
kubectl apply -f nbgrader-claim.yml
```

On our nbgrader share we have two subfolders called __ima__ and __dat__ for different disciplines. These folders contain a __nbgrader_config.py__. See [ima nbgrader_config.py](https://github.com/AnotherCodeArtist/KuberHub/blob/master/nfs/nbgrader/ima/nbgrader_config.py) and [dat nbgrader_config.py](https://github.com/AnotherCodeArtist/KuberHub/blob/master/nfs/nbgrader/dat/nbgrader_config.py).

Every user needs to have this file. Therefore, we have a script called [post_start.sh](https://github.com/AnotherCodeArtist/KuberHub/blob/master/nfs/nbgrader/post_start.sh)

This script copies, according to the discipline, the right nbgrader_config.py to the users pod.

## JupyterHub

Now, we are ready to deploy JupyterHub.

```bash
kubectl apply -f config.yml
```