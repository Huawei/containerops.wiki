#Kubernetes 1.7 HA 高可用集群部署


本文档将介绍如何使用二进制包手动部署一个高可用的Kubernetes 1.7集群

目的：
> 1 尽快我们可以使用kubeadm快速初始化一个Kubernetes集群，但是当前kubeadm还不能用于生产环境，同事kubeadm搭建的集群环境Master节点不是HA的，ETCD也没有进行集群化部署。
> 2 我们更希望运维、开发人员能通过一步步的部署方式来学习了解Kubernetes集群的配置关系，各组件的交互原理能够快速的解决实际问题
> 3 本文档采用了 TLS 双向认证、RBAC授权等严格的安全机制，建议从头开始部署，否则会出现大量的认证、授权失败问题。

## 1.环境准备

### 1.1 系统环境
* cfssl CA证书命令行工具
* Kubernetes 1.7.4
* Docker 17.04.0-ce
* Etcd 3.2.6
* Flanneld 0.7.1 vxlan 网络
* TLS 认证通信 (所有组件，如 etcd、kubernetes master 和 node)
* RBAC 授权
* kubelet TLS BootStrapping
* kubedns、dashboard、heapster (influxdb、grafana)、EFK (elasticsearch、fluentd、kibana) 插件

节点配置如下
Proxy: 10.138.232.140  (部署HAProxy)
Node00: 10.138.48.164  (etcd master node docker Calico)
Node01: 10.138.232.252 (etcd master node docker Calico)
Node02: 10.138.24.24   (etcd master node docker Calico)

### 1.2 安装包下载

> cfssl

```
安装CFSSL
wget https://pkg.cfssl.org/R1.2/cfssl_linux-amd64
chmod +x cfssl_linux-amd64
sudo mv cfssl_linux-amd64  /usr/local/cfssl/cfssl

wget https://pkg.cfssl.org/R1.2/cfssljson_linux-amd64
chmod +x cfssljson_linux-amd64
sudo mv cfssljson_linux-amd64 /usr/local/cfssl/cfssljson

wget https://pkg.cfssl.org/R1.2/cfssl-certinfo_linux-amd64
chmod +x cfssl-certinfo_linux-amd64
sudo mv cfssl-certinfo_linux-amd64 /usr/local/cfssl/cfssl-certinfo

export PATH=/opt/cfssl:$PATH

mkdir ca
cd ca
cfssl print-defaults config > config.json
cfssl print-defaults csr > csr.json

可以创建config文件和csr文件 查看基本结构
```

> etcd
```
  wget https://github.com/coreos/etcd/releases/download/v3.2.6/etcd-v3.2.6-linux-amd64.tar.gz
  tar -xvf etcd-v3.2.6-linux-amd64.tar.gz
  sudo mv etcd-v3.2.6-linux-amd64/etcd* /usr/local/etcd
```
> calico
```
shell
```
> kubernetes
```
shell
```


## 2 创建CA证书

> kubernetes各组件及其依赖的组件需要使用 TLS 证书对通信进行加密，本文档使用 CloudFlare 的 PKI 工具集 [cfssl](https://github.com/cloudflare/cfssl) 来生成 Certificate Authority (CA) 证书和秘钥文件，CA 是自签名的证书，用来签名后续创建的其它 TLS 证书。
ps：cfssl是kubernetes体系推荐的常用的证书工具，但是此工具还没有找到像openssl支持证书中多个“O”[org]的支持办法。知道的同学欢迎联系我告知一下(万分感谢)。

由于etcd 和 kubernets的证书体系本身已经较为复杂，我们这里在描述清楚证书关系的情况下，尽量减少证书的结构复杂度，采用以下方式来规划证书的生成策略:

```
-> root-ca
--> etcd-root-ca 所有和ETCD相关的证书 都由此证书签发
----> etcd-server-ca 用于client端验证Server端的证书[所有的节点使用同一个证书]
----> etcd-peer-ca ETCD peer之间认证的证书[不同的节点单独生成证书]
----> etcd-client-ca etcd ETCD各种客户端证书
------> etcd-client-flannel-ca flannel作为客户端访问ETCD的集群
------> etcd-client-calico-ca calico作为客户端访问ETCD的集群
------> etcd-client-kubernetes-ca kubernetes作为客户端访问ETCD的集群
------> etcd-client-xxxx-ca 很多其他kubernetes生态的组件都需要ETCD作为数据存储后续更过配置
--> kubernetes-root-ca 所有和kubernetes相关的证书 都由此证书签发,除了api-server的证书外其他都需要对应kubernetes RBAC系统
----> kubernetes-system-ca 所有集群配置相关的证书都由此证书签发
------> kubernetes-api-server-ca api-server向客户端或其他组件提供验证的证书[所有的节点使用同一个证书]
------> kubernetes-controller-manager-ca 签发system:kube-controller-manager的ClusterRoleBindings证书[所有的节点使用同一个证书]
------> kubernetes-scheduler-ca 签发system:kube-scheduler的ClusterRoleBindings证书[所有的节点使用同一个证书]
------> kubernetes-kubeproxy-ca 签发system:kube-proxy的ClusterRoleBindings证书 [所有的节点使用同一个证书]
------> kubernetes-kubelet-ca 签发kubelet用system:nodes的ClusterRoleBindings证书，注意证书中的CN和O属性[不同的节点单独生成证书]
------> kubernetes-services-account-ca
----> kubernetes-client-ca 所有和kubernetes 集群外部访问相关的证书 都由此证书签发(不确认是否可以 基于:kubernetes-system-ca的子证书信任 kubernetes-client-ca的子证书)
------> kubernetes-kubectl-admin-ca

所有和 Service Accounts(简称SA) 以及 Admission Controller(简称AC) 对应的证书暂时忽略
kubernetes中 各组件对POD提供访问能力都要通过SA和AC相关证书的配置来进行身份控制，具体机制细节明确后补充此部分

```
