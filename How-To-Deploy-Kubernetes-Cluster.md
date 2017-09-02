#Kubernetes 1.7 HA 高可用集群部署


本文档将介绍如何使用二进制包手动部署一个高可用的Kubernetes 1.7集群

目的：
> 1 尽快我们可以使用kubeadm快速初始化一个Kubernetes集群，但是当前kubeadm还不能用于生产环境，同事kubeadm搭建的集群环境Master节点不是HA的，ETCD也没有进行集群化部署。
> 2 我们更希望运维、开发人员能通过一步步的部署方式来学习了解Kubernetes集群的配置关系，各组件的交互原理能够快速的解决实际问题
> 3 本文档采用了 TLS 双向认证、RBAC授权等严格的安全机制，建议从头开始部署，否则会出现大量的认证、授权失败问题。

## 1.环境准备

### 1.1 系统环境
Kubernetes 1.7.4
Docker 17.04.0-ce
Etcd 3.2.6
Flanneld 0.7.1 vxlan 网络
TLS 认证通信 (所有组件，如 etcd、kubernetes master 和 node)
RBAC 授权
kubelet TLS BootStrapping
kubedns、dashboard、heapster (influxdb、grafana)、EFK (elasticsearch、fluentd、kibana) 插件

节点配置如下
Proxy: 10.138.232.140  (部署HAProxy)
Node00: 10.138.48.164  (etcd master node docker Calico)
Node01: 10.138.232.252 (etcd master node docker Calico)
Node02: 10.138.24.24   (etcd master node docker Calico)

### 1.2 安装包下载

>cfssl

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

>etcd
```
  wget https://github.com/coreos/etcd/releases/download/v3.2.6/etcd-v3.2.6-linux-amd64.tar.gz
  tar -xvf etcd-v3.2.6-linux-amd64.tar.gz
  sudo mv etcd-v3.2.6-linux-amd64/etcd* /usr/local/etcd
```
calico
```
```
kubernetes
```
```
## 2 创建CA证书
kubernetes各组件及其依赖的组件需要使用 TLS 证书对通信进行加密，本文档使用 CloudFlare 的 PKI 工具集 [cfssl](https://github.com/cloudflare/cfssl) 来生成 Certificate Authority (CA) 证书和秘钥文件，CA 是自签名的证书，用来签名后续创建的其它 TLS 证书。
ps：cfssl是kubernetes体系推荐的常用的证书工具，但是此工具还没有找到像openssl支持证书中多个“O”[org]的支持办法。知道的同学欢迎联系我告知一下(万分感谢)。

用户定义
k8s 具备sudo权限


cfssl通常是通过两套配置用的json来定义一套完整的证书体系
总体config配置以及具体的证书签名CSR配置

我们先来看config配置
cat ca-config
{
  "signing":{
    "default":{
      "expiry":"43800h"
    },
    "profiles":{
      "etcd":{
        "expiry":"43800h",
        "usages":[
          "signing",
          "key encipherment",
          "server auth",
          "client auth"
        ]
      },
      "kubernetes":{
        "expiry":"43800h",
        "usages":[
          "signing",
          "key encipherment",
          "server auth",
          "client auth"
        ]
      }
    }
  }
}

ca-config.json：可以定义多个 profiles，分别指定不同的过期时间、使用场景等参数；后续在签名证书时使用某个 profile；
signing：表示该证书可用于签名其它证书；生成的 ca.pem 证书中 CA=TRUE；
server auth：表示 client 可以用该 CA 对 server 提供的证书进行验证；
client auth：表示 server 可以用该 CA 对 client 提供的证书进行验证；

PS:
  1、server auth & client auth 就是我们后面进行TLS 双向认证的基础
  2、在这里我们只生成几个根证书，后续的步骤中我们还会使用相关的根证书来创建不同的子证书
  2、由于etcd 和 kubernets的证书体系本身已经较为复杂，我们这里在描述清楚证书关系的情况下，尽量减少证书的结构复杂度，采用以下方式来规划证书的生成策略
  -> root-ca </br>
  --> etcd-root-ca 所有和ETCD相关的证书 都由此证书签发</br>
  ----> etcd-server-ca ETCD 每个Node的证书</br>
  ----> etcd-peer-ca ETCD peer之间通信的证书</br>
  ------> etcd-client-flannel-ca flannel作为客户端访问ETCD的集群</br>
  ------> etcd-client-calico-ca calico作为客户端访问ETCD的集群</br>
  ------> etcd-client-kubernetes-ca kubernetes作为客户端访问ETCD的集群</br>
  --> kubernetes-root-ca </br>
  ----> kubernetes-client-ca </br>
  ------> kubernetes-client-ca </br>
  ------> kubernetes-client-ca </br>
  ----> kubernetes-server-ca </br>


#--生成root ca csr 证书--------------------------------------------------------
cat > ./root-ca/root-ca-csr.json <<EOF
{
  "CN": "root-ca",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "CN",
      "ST": "BeiJing",
      "L": "BeiJing",
      "O": "k8s",
      "OU": "System"
    }
  ]
}
EOF
cfssl gencert -initca ./root-ca/root-ca-csr.json | cfssljson -bare ./root-ca/root-ca

#--生成etcd root ca csr 证书--------------------------------------------------------
cat > ./etcd-ca/etcd-root-ca-csr.json <<EOF
{
  "CN": "etcd-root-ca",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "CN",
      "ST": "BeiJing",
      "L": "BeiJing",
      "O": "k8s",
      "OU": "System"
    }
  ]
}
EOF

cfssl gencert \
    -ca=./root-ca/root-ca.pem \
    -ca-key=./root-ca/root-ca-key.pem \
    -config=./ca-config.json \
    -profile=etcd ./etcd-ca/etcd-root-ca-csr.json \
    | cfssljson -bare ./etcd-ca/etcd-root-ca

#--kubernetes root ca csr 证书--------------------------------------------------------

cat > ./kubernetes-ca/kubernetes-root-ca-csr.json <<EOF
{
  "CN": "kubernetes-root-ca",
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "CN",
      "ST": "BeiJing",
      "L": "BeiJing",
      "O": "k8s",
      "OU": "System"
    }
  ]
}
EOF

cfssl gencert \
    -ca=./root-ca/root-ca.pem \
    -ca-key=./root-ca/root-ca-key.pem \
    -config=./ca-config.json \
    -profile=kubernetes ./kubernetes-ca/kubernetes-root-ca-csr.json \
    | cfssljson -bare ./kubernetes-ca/kubernetes-root-ca

2 集群

3 etcd 高可用集群部署
在kubernetes生态系统中，很多组件都采用ETCD作为数据存储，这里我们部署一个三个节点的ETCD集群

etcd-host00:10.138.48.164
etcd-host01:10.138.232.252
etcd-host02:10.138.24.24

export NODE_NAME=etcd-host0 # 当前部署的机器名称(随便定义，只要能区分不同机器即可)
export NODE_IP=10.64.3.7 # 当前部署的机器 IP
export NODE_IPS="10.64.3.7 10.64.3.8 10.66.3.86" # etcd 集群所有机器 IP

# etcd 集群间通信的IP和端口
export ETCD_NODES=etcd-host0=https://10.64.3.7:2380,etcd-host1=https://10.64.3.8:2380,etcd-host2=https://10.66.3.86:2380
# 导入用到的其它全局变量：ETCD_ENDPOINTS、FLANNEL_ETCD_PREFIX、CLUSTER_CIDR
source /root/local/bin/environment.sh



#----------------------------------------------------------


cat > ./etcd-ca/etcd-ca-config.json <<EOF
{
    "signing": {
        "default": {
            "expiry": "43800h"
        },
        "profiles": {
            "server": {
                "expiry": "43800h",
                "usages": [
                    "signing",
                    "key encipherment",
                    "server auth"
                ]
            },
            "client": {
                "expiry": "43800h",
                "usages": [
                    "signing",
                    "key encipherment",
                    "client auth"
                ]
            },
            "peer": {
                "expiry": "43800h",
                "usages": [
                    "signing",
                    "key encipherment",
                    "server auth",
                    "client auth"
                ]
            }
        }
    }
}
EOF


cat > ./etcd-ca/etcd-server.json <<EOF
{
    "CN": "etcd-server",
    "hosts": ["10.138.48.164","10.138.232.252","10.138.24.24"],
    "key": {
        "algo": "rsa",
        "size": 2048
    },
    "names": [
        {
          "C": "CN",
          "ST": "BeiJing",
          "L": "BeiJing",
          "O": "k8s",
          "OU": "System"
        }
    ]
}
EOF

cfssl gencert \
    -ca=./etcd-ca/etcd-root-ca.pem \
    -ca-key=./etcd-ca/etcd-root-ca-key.pem \
    -config=./etcd-ca-config.json \
    -profile=server ./etcd-ca/etcd-server.json \
    | cfssljson -bare ./etcd-ca/etcd-server

#----------------------------------------------------------
cat > ./etcd-ca/etcd-client.json <<EOF
{
    "CN": "etcd-client",
    "hosts": ["10.138.48.164","10.138.232.252","10.138.24.24","10.138.232.140"],
    "key": {
        "algo": "rsa",
        "size": 2048
    },
    "names": [
        {
          "C": "CN",
          "ST": "BeiJing",
          "L": "BeiJing",
          "O": "k8s",
          "OU": "System"
        }
    ]
}
EOF

cfssl gencert \
    -ca=./etcd-ca/etcd-root-ca.pem \
    -ca-key=./etcd-ca/etcd-root-ca-key.pem \
    -config=./etcd-ca-config.json \
    -profile=client ./etcd-ca/etcd-client.json \
    | cfssljson -bare ./etcd-ca/etcd-client

#----------------------------------------------------------
cat > ./etcd-ca/etcd-peer-00.json <<EOF
{
    "CN": "etcd-peer-00",
    "hosts": ["10.138.48.164"],
    "key": {
        "algo": "rsa",
        "size": 2048
    },
    "names": [
        {
          "C": "CN",
          "ST": "BeiJing",
          "L": "BeiJing",
          "O": "k8s",
          "OU": "System"
        }
    ]
}
EOF

cfssl gencert \
    -ca=./etcd-ca/etcd-root-ca.pem \
    -ca-key=./etcd-ca/etcd-root-ca-key.pem \
    -config=./etcd-ca-config.json \
    -profile=peer ./etcd-ca/etcd-peer-00.json \
    | cfssljson -bare ./etcd-ca/etcd-peer-00

#----------------------------------------------------------
cat > ./etcd-ca/etcd-peer-01.json <<EOF
{
    "CN": "etcd-peer-01",
    "hosts": ["10.138.232.252"],
    "key": {
        "algo": "rsa",
        "size": 2048
    },
    "names": [
        {
          "C": "CN",
          "ST": "BeiJing",
          "L": "BeiJing",
          "O": "k8s",
          "OU": "System"
        }
    ]
}
EOF

cfssl gencert \
    -ca=./etcd-ca/etcd-root-ca.pem \
    -ca-key=./etcd-ca/etcd-root-ca-key.pem \
    -config=./etcd-ca-config.json \
    -profile=peer ./etcd-ca/etcd-peer-01.json \
    | cfssljson -bare ./etcd-ca/etcd-peer-01

#----------------------------------------------------------
cat > ./etcd-ca/etcd-peer-02.json <<EOF
{
    "CN": "etcd-peer-02",
    "hosts": ["10.138.24.24"],
    "key": {
        "algo": "rsa",
        "size": 2048
    },
    "names": [
        {
          "C": "CN",
          "ST": "BeiJing",
          "L": "BeiJing",
          "O": "k8s",
          "OU": "System"
        }
    ]
}
EOF

cfssl gencert \
    -ca=./etcd-ca/etcd-root-ca.pem \
    -ca-key=./etcd-ca/etcd-root-ca-key.pem \
    -config=./etcd-ca-config.json \
    -profile=peer ./etcd-ca/etcd-peer-02.json \
    | cfssljson -bare ./etcd-ca/etcd-peer-02

拷贝密钥对到所有的节点

配置ETCD 启动配置文件



4 配置master节点

通过 kubectl 配置 kube.conf

配置Docker & 容器网络

配置Node节点

部署 DNS 插件
部署 Dashboard 插件
部署 Heapster 插件
部署 EFK 插件
