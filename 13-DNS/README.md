## DNS Server

We will implement a DNS within our cluster to assist with Service to Service communication.

CoreDNS is an open-source solution that typically comes preconfigured in clusters deployed by Kubeadm. However
as we have manually deployed our cluster we will need to add it ourselves.

### What problem are we solving

Lets take a look at an example as that may better describe it.
We have created a clusterip service to expose an existing nginx pod internally to a linux container within our cluster. 

The test pod and service configurations:
-   [nginx.yaml](../K8build-part-2/nginx.yaml) (our web server we will try to contact)
-   [netutils.yaml](../K8build-part-2/netutils.yaml) (this is a test pod that contains basic network tools)
-   [nginx-clusterip-service.yaml](../K8build-part-2/nginx-clusterip-service.yaml)

Once we apply our nginx-clusterip-service we can see that it has an ip configured:
```
root@lima-jumpbox:~/k8build-part-2# kubectl get -o wide service 
NAME                      TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE   SELECTOR
kubernetes                ClusterIP   10.0.0.1     <none>        443/TCP   13d   <none>
nginx-clusterip-service   ClusterIP   10.0.0.161   <none>        80/TCP    53m   app=nginx
```

Please note this IP was changed as the original was on the different range, this will be discussed later in the document.

Next, lets exec into our netutils container:
```
root@lima-jumpbox:~/k8build-part-2# kubectl exec --stdin --tty netutils -- /bin/bash
```

From here lets test a curl to our nginx server via the cluster-ip service we created:

Via IP:
```
netutils:/# curl 10.0.0.161:80

<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
```

Now lets try using a DNS name instead
```
netutils:/# curl nginx-clusterip-service:80
curl: (6) Could not resolve host: nginx-clusterip-service (Could not contact DNS servers)
```

This is our issue, we have no way of communicating with the cluster-ip via DNS and therefore its nginx endpoint. This is a problem as when we start to configure larger deployments:
-   We would need to know the IP of the service, this is impractical as it assigns the IP at runtime to the service. Making it more complex to reference the service in the same deployment file.
-   DHCP leases exist meaning the IPs will change and require updating the configuration.

Implementing a DNS system should resolve this making for a cleaner environment, more readable and easier to maintain.

### coreDNS parts and how it works

Typically coreDNS will have the following components.

#### DNS service
This is the service that the pods use to interact with DNS pods,this service's Cluster-IP is the IP of our "DNS server"
It needs to match what we define as the DNS server in the kubelet configuration.

#### DNS pods
These are the running DNS server pods that do the actual lookup. Unlike a typical DNS server, these pods usually do not contain or maintain a zone file, instead they gather the information they need from the etcd database via the kube-apiserver. They then monitor the kube-apiserver for any updates or changes and modify their cache as such.

#### DNS corefile
This is of the type "configmap", it holds the configuration of the DNS, this corefile is mounted onto the DNS pods when they are created.

#### Actual application Pods
Now when we create a new pod, inside the /etc/resolv.conf we will see the the Cluster-IP of the DNS service as the nameserver. It will use this namesever for its DNS requests. This value is handled by the kubelet configuration.

### Prerequisites

We added the range to the kube-apiserver.service file on the Control Server:

```
root@server:~# cat /etc/systemd/system/kube-apiserver.service
  --service-cluster-ip-range=10.32.0.0/24 \
```
However after doing this we noticed that main ip of kubernetes cluster IP service remained the same and on a different range:
```
NAME                      TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)        AGE
kubernetes                ClusterIP   10.0.0.1     <none>        443/TCP        22d
```

This is a problem as this Cluster IP needs to to be on the same range as our services. It turns out changing this IP is a non-trivial task. So instead we will work around it.

Instead of changing the range to match our existing configuration, we will change it to match the kubernetes Cluster IP above.

So we should now see this:
```
root@server:~# cat /etc/systemd/system/kube-apiserver.service | grep service-cluster-ip-range
  --service-cluster-ip-range=10.0.0.0/24 \
```

Once this is done we reach another issue, the original certificate generated for our Kube-apiserver was generated for a different IP.
``` 
[WARNING] plugin/kubernetes: Kubernetes API connection failure: Get "https://10.0.0.1:443/version": x509: certificate is valid for 127.0.0.1, 10.32.0.1, not 10.0.0.1
```

Now that we are working with the kubernetes cluster IP above. We will generate a new CSR using this IP instead and then have it signed by our CA. Once done we will replace it on our master server.

Within our ca.conf file we will add the correct IP
```
[kube-api-server_alt_names]
IP.0  = 127.0.0.1
IP.1  = 10.0.0.1
DNS.0 = kubernetes
DNS.1 = kubernetes.default
DNS.2 = kubernetes.default.svc
DNS.3 = kubernetes.default.svc.cluster
DNS.4 = kubernetes.svc.cluster.local
DNS.5 = server.kubernetes.local
DNS.6 = api-server.kubernetes.local

[kube-api-server_distinguished_name]
CN = kubernetes
C  = US
ST = Washington
L  = Seattle
```

As we are just creating one certificate we will need to manually specify the section of the ca.conf when generating the csr:
```
openssl req -new -key "kube-api-server.key" -sha256 -config "ca.conf" -section "kube-api-server" -out "kube-api-server.csr"
```
Next we sign the CSR with our CA private key:
```
openssl x509 -req -days 3653 -in "kube-api-server.csr" -copy_extensions copyall -sha256 -CA "ca.crt" -CAkey "ca.key" -CAcreateserial -out "kube-api-server.crt"
```
Copy to our master server:
```
scp kube-api-server.crt root@server:~/
```

Finally I chose to directly copy over the existing certificate to keep thing neat:
```
cp kube-api-server.crt /var/lib/kubernetes/kube-api-server.crt
```

Restart the systemd service so it starts using the new certificate:
```
systemctl restart kube-apiserver
```

As this certificate is also required by etcd, we also replaced it on that side too:
```
cp /var/lib/kubernetes/kube-api-server.crt /etc/etcd/kube-api-server.crt
```

## Configure DNS

Looking online I managed to find an [existing yaml](corednsoriginal.yaml) file with the (mostly) configuration we need.

I separated the parts I needed itn 2 seperate files:

-   The DNS components in the form of a deployment - [corednsdeploment.yaml](corednsdeploment.yaml)
-   A seperate file for the service of the DNS [corednsservice.yaml](corednsservice.yaml). This is were the IP for the service is

Several objects will be created are now created in the kube-system namespace:
```
root@lima-jumpbox:kubectl get all -n kube-system

NAME                                      READY   STATUS    RESTARTS         AGE
pod/coredns-77c6799757-nkqj4              1/1     Running   0                32d
pod/coredns-77c6799757-rzlm8              1/1     Running   0                32d
pod/csi-nfs-controller-5fb889b4c6-6v8k7   5/5     Running   11 (3d10h ago)   20d
pod/csi-nfs-node-brl9l                    3/3     Running   1 (3d10h ago)    20d
pod/csi-nfs-node-rzxvj                    3/3     Running   1 (3d10h ago)    20d

NAME               TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)                  AGE
service/kube-dns   ClusterIP   10.0.0.10    <none>        53/UDP,53/TCP,9153/TCP   39d

NAME                          DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR            AGE
daemonset.apps/csi-nfs-node   2         2         2       2            2           kubernetes.io/os=linux   20d

NAME                                 READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/coredns              2/2     2            2           32d
deployment.apps/csi-nfs-controller   1/1     1            1           20d

NAME                                            DESIRED   CURRENT   READY   AGE
replicaset.apps/coredns-77c6799757              2         2         2       32d
replicaset.apps/csi-nfs-controller-5fb889b4c6   1         1         1       20d
```

## Results and conclusion

Now when we re-run our test from the beginning:
```
netutils-node0:/# curl nginx-clusterip-service:80
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
```

We can successfully curl our my-nginx pod via its corresponding cluster-ip service!
