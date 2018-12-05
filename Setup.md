# Setup of the Kubernetes Cluster

Three Debian9 VM's were used for this setup.

## Installing Docker on Debian 9

<https://docs.docker.com/install/linux/docker-ce/debian/>

## Installing kubeadm, kubelet, kubectl

<https://kubernetes.io/docs/setup/independent/install-kubeadm/>

## Creating a cluster

Before creating the cluster, swap needs to be disabled

```bash
$ swapoff -a
```

and all swap entries must be removed from __/etc/fstab__

```bash
$ reboot
```

<https://kubernetes.io/docs/setup/independent/create-cluster-kubeadm/>