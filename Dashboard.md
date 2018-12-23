# Dashboard

Apply the file from <https://github.com/AnotherCodeArtist/KuberHub/blob/master/Dashboard/> to deploy the Dashboard:

```bash
kubectl apply -f kubernetes-dashboard.yml
```

## API Server

<http://www.joseluisgomez.com/containers/kubernetes-dashboard/>
<https://github.com/kubernetes/dashboard/wiki/Creating-sample-user>

With this approach we need to install user certificates in the browser.

Extracting certificates from the kubeconfig file:

```bash
grep 'client-certificate-data' ~/.kube/config | head -n 1 | awk '{print $2}' | base64 -d >> kubecfg.crt
grep 'client-key-data' ~/.kube/config | head -n 1 | awk '{print $2}' | base64 -d >> kubecfg.key
openssl pkcs12 -export -clcerts -inkey kubecfg.key -in kubecfg.crt -out kubecfg.p12 -name "kubernetes-client"
```

Import the generated kubecfg.p12 certificate into your Trusted Root Store.
To copy the __.p12 file__ to the client, use:

```bash
scp <filename> <user>@<ip>:<path>
```

Apply the following files from <https://github.com/AnotherCodeArtist/KuberHub/blob/master/Dashboard/>:

```bash
kubectl apply -f service-account.yml
kubectl apply -f cluster-role-binding.yml
```

Create a Bearer Token:

```bash
kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | grep admin-user | awk '{print $1}')
```

Now the Dashboard is accessible via <https://<master-nodeIP>/api/v1/namespaces/kube-system/services/https:kubernetes-dashboard:/proxy/>

## NodePort

<https://github.com/kubernetes/dashboard/wiki/Accessing-Dashboard---1.7.X-and-above>

To access the Dashboard via NodePort we need to edit the __kubernetes-dashboard__ service.

```bash
kubectl -n kube-system edit service kubernetes-dashboard
```

Change the __type: ClusterIP__ to __type: NodePort__.

To get the port on which the Dashboard was exposed, we use

```bash
kubectl -n kube-system get service kubernetes-dashboard
```

Now, the Dashboard can be accessed via <https://<master-nodeIP>:port>

## Ingress

<https://kubernetes.io/docs/concepts/services-networking/ingress/>

Coming Soon
