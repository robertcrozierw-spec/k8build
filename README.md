# K8build

Personal project to build Kubernetes cluster from scratch.
Main learning goal is to gain a bottom up understanding of Kubernetes clusters and some of the additional components that are typically included.
I will be initially following steps in the Kubernetes the hard way found here:
https://github.com/kelseyhightower/kubernetes-the-hard-way/blob/master/docs/03-compute-resources.md

However, once completed I will be adding additional components such as coreDNS, MetalLB and Dynamic storage. Finally for testing I deploy this [aks-store-demo application](https://github.com/Azure-Samples/aks-store-demo). 
Some of this content was initially done in another repo: [K8build-part-2](../K8build-part-2/) however, I have decided it is better suited here and am in the process of migrating it as such.

## Contents

- [Prerequisites: Lima and the VMs](./00-Prerequisites/)
- [1. Configure Jumpbox](./01-Configure-Jumpbox/)
- [2. Configure Compute Resources](./02-Configure-Compute-Resources/)
- [3. PKI Theory](./03-PKI-Theory/)
- [4. Certificate Generation](./04-Certificate-Generation/)
- [5. Kubeconfigs](./05-Kubeconfigs/)
- [6. Generating Data Encryption Config and Key](./06-Generating-Data-Encryption-Config-And-Key/)
- [7. Bootstrapping etcd Cluster](./07-Bootstrapping-etcd/)
- [8. Bootstrapping Kubernetes Control Plane](./08-Bootstrapping-Kubernetes-Control-Plane/)
- [9. Bootstrapping Kubernetes Worker Nodes](./09-Bootstrapping-Kubernetes-Worker-Nodes/)
- [10. Configuring Kubectl](./10-Configuring-kubectl/)
- [11. Pod Network Routes](./11-Pod-Network-Routes/)
- [12. Troubleshooting](./12-Troubleshooting/)








