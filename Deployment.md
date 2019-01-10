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
After creating the folders, their permissions must be set. 

Additionally, the ownership of the nbgrader folder must be set to the id of the user and group that manages the assignments. In this case the user _teacher_ and the group _teachers_ are used. This is necesarry for nbgrader to work properly.
```bash
chmod -R 777 users
chmod -R 777 nbgrader

chown -R teacher:teachers nbgrader
``` 

The user share will be used to persist the different users data and the nbgrader share will be used to distribute course and assignment files created with the nbgrader.

The [/etc/exports](https://github.com/AnotherCodeArtist/KuberHub/blob/master/etc/exports) file must be adopted to contain the exported paths. After adapting the file, the command `exportfs -ra` must be executed.

### JupyterHub Database PV

Now we need a Persistent Volume which is mounted by JupyterHub to persist the database of the hub. The PVC is created by the hub, so there is no need to take care of it. 

To create the PV, the file [nfs-pv.yml](https://github.com/AnotherCodeArtist/KuberHub/blob/master/nfs-pv.yml) is used:

```bash
kubectl apply -f nfs-pv.yml
```
## Setting up Helm & JupyterHub
Sources:

https://zero-to-jupyterhub.readthedocs.io/en/latest/setup-helm.html
https://zero-to-jupyterhub.readthedocs.io/en/latest/setup-jupyterhub.html

### Helm
This guide uses Helm to deploy JupyterHub. To be able to use Helm, it must be installed at first:
```bash
curl https://raw.githubusercontent.com/kubernetes/helm/master/scripts/get | bash
```
Afterwards, a Service Account must be created:
```bash
kubectl --namespace kube-system create serviceaccount tiller # creating the Service Account

kubectl create clusterrolebinding tiller --clusterrole cluster-admin --serviceaccount=kube-system:tiller # give Service Account permission to manage the cluster
 
helm init --service-account tiller --wait # initialize
```
Eventually, Helm must be secured:
```bash
kubectl patch deployment tiller-deploy --namespace=kube-system --type=json --patch='[{"op": "add", "path": "/spec/template/spec/containers/0/command", "value": ["/tiller", "--listen=localhost:44134"]}]'
```

### JupyterHub
Helm uses a file called [config.yml](https://github.com/AnotherCodeArtist/KuberHub/blob/master/config.yml) that is used to configure the JupyterHub deployment to ones needs. This file must be present on the master node.

At first, a security token must be generated:
```bash
openssl rand -hex 32
```
This token must be inserted into the `config.yml`:
```bash
proxy:
  secretToken: "xxxxxxxx" # generated token
```

Afterwards, the repository of the Helm chart must be added to Helm:
```bash
helm repo add jupyterhub https://jupyterhub.github.io/helm-chart/
helm repo update
```
Afterwards, the chart must be installed:
```bash
RELEASE=jhub
NAMESPACE=jhub

helm upgrade --install $RELEASE jupyterhub/jupyterhub \
  --namespace $NAMESPACE  \
  --version 0.7.0 \
  --values config.yml
```
To upgrade the deployment if the configuration is changed, the same command is applied.

After completing these steps, JupyterHub should be up and running. However, logging in is __not__ possible yet due to the lack of a Storage Class and a PV & PVC for the nbgrader.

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

## Nbgrader

For the nbgrader to work appropriately, we need a nbgrader share. Therefore, we use a [PV](https://github.com/AnotherCodeArtist/KuberHub/blob/master/nbgrader-pv.yml) and [PVC](https://github.com/AnotherCodeArtist/KuberHub/blob/master/nbgrader-claim.yml): 

```bash
kubectl apply -f nbgrader-pv.yml
kubectl apply -f nbgrader-claim.yml
```
It is important that PV and PVC for the nbgrader are created __in__ the namespace containing the JupyterHub deployment.

On our nbgrader share we have two subfolders called __ima__ and __dat__ for different disciplines. These folders contain a __nbgrader_config.py__. See [ima nbgrader_config.py](https://github.com/AnotherCodeArtist/KuberHub/blob/master/nfs/nbgrader/ima/nbgrader_config.py) and [dat nbgrader_config.py](https://github.com/AnotherCodeArtist/KuberHub/blob/master/nfs/nbgrader/dat/nbgrader_config.py).

Every user needs to have this file. Therefore, we have a script called [post_start.sh](https://github.com/AnotherCodeArtist/KuberHub/blob/master/nfs/nbgrader/post_start.sh)

This script copies, according to the discipline, the right nbgrader_config.py to the users pod.

After completing the steps above, the setup of JupyterHub is completed and it should be possible to login with LDAP and start a singleuser server.
