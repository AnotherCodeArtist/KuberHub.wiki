# Setup of the Kubernetes Cluster

Three Debian9 VM's were used for this setup.

## Installing Docker CE on Debian 9

<https://docs.docker.com/install/linux/docker-ce/debian/>

Install Docker CE on all three machines:

```bash
apt-get update
apt-get install \
   apt-transport-https \
   ca-certificates \
   curl \
   gnupg2 \
   software-properties-common
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo apt-key add -
add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/debian \
   $(lsb_release -cs) \
   stable"
apt-get update
apt-get install docker-ce
```

Verify Docker CE installation:

```bash
docker run hello-world
```

## Installing kubeadm, kubelet, kubectl

<https://kubernetes.io/docs/setup/independent/install-kubeadm/>

Install these packages on all three machines:

```bash
apt-get update && apt-get install -y apt-transport-https curl
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -
cat <<EOF >/etc/apt/sources.list.d/kubernetes.list
deb https://apt.kubernetes.io/ kubernetes-xenial main
EOF
apt-get update
apt-get install -y kubelet kubeadm kubectl
apt-mark hold kubelet kubeadm kubectl
```

## Creating a cluster

<https://kubernetes.io/docs/setup/independent/create-cluster-kubeadm/>

Before creating the cluster, swap needs to be disabled on all machines

```bash
swapoff -a
```

and all swap entries must be removed from __/etc/fstab__.

```bash
sudo systemctl mask dev-sdXX.swap
```

Reboot the machines:

```bash
reboot
```

## Initializing the master

On one machine, which will act as the Kubernetes master, run

```bash
kubeadm init
```

After completion run:

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

## Installing a pod network add-on

On the master node install the Weave Net plugin, so that the pods can communicate with each other:

```bash
kubectl apply -f "https://cloud.weave.works/k8s/net?k8s-version=$(kubectl version | base64 | tr -d '\n')"
```

Verify that the network works:

```bash
kubectl get pods --all-namespaces
```

## Joining Nodes to the Master

Join the other two machines to the master, with the output from the __kubeadm init__ command:

On the two machines, which will act as the worker nodes, run:

```
kubeadm join --token <token> <master-ip>:<master-port> --discovery-token-ca-cert-hash sha256:<hash>
```

Verify, that the nodes have joined the cluster:

```bash
kubectl get nodes
```
