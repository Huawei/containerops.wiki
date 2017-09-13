## Kubernetes 1.7 HA 高可用集群部署


本文档将介绍如何使用二进制包手动部署一个高可用的Kubernetes 1.7集群

目的：
> 1 尽管可以使用kubeadm快速初始化一个Kubernetes集群，但是当前kubeadm还不能用于生产环境，kubeadm搭建的集群环境Master节点不是HA的，ETCD也没有进行集群化部署。

> 2 kubemini 也只是单节点的 kubernetes 工具

> 3 kops 目前只支持AWS，还没有对其他云进行支持

> 4 国人 开源的 kubekit 为离线安装kubernetes 集群做出了尝试，但是对于CA HA 方面处理的较少，同时也欠缺灵活定制能力

> 5 同时我们更希望运维、开发人员能通过step by step的部署方式来深入了解Kubernetes集群的配置关系，各组件的依赖关系、交互原理。以能够根据自己的需要决定Kubernetes的部署形态并快速的解决实际问题。

* 本文档采用了 TLS 双向认证、RBAC授权等严格的安全机制，需要从头开始部署，否则会出现大量的认证、授权失败问题。同时 TLS 也是一把双刃剑，在安全加密和负载效率之间如何取得平衡也是我们关心的问题，欢迎大家联系我们广泛交流。

## 集群设计理念

整体集群设计规划
```

                      ┌─────────────────────────────────────────────────────────────────────────┐                    
                      │                             10.138.232.140                              │                    
                      │                                 HAProxy                                 │                    
                      └──▲─────────────────────────────────▲────────────────────────────────▲───┘                    
                         │                                 │                                │                        
                         │        ┌────────────────────────┴────────────────────────┐       │                        
                         │        │                  10.138.48.164                  │       │                        
                         │        │┌──────────────┐┌──────────────┐┌──────────────┐ │       │                        
                         │        ││     ETCD     ││  kubernetes  ││  kubernetes  │ │       │                        
                         │        ││              ││    master    ││     node     │ │       │                        
                         │        │└──────────────┘└──────────────┘└──────────────┘ │       │                        
                         │        └─────────────────────────────────────────────────┘       │                        
┌────────────────────────┴────────────────────────┐               ┌─────────────────────────┴───────────────────────┐
│                 10.138.232.252                  │               │                  10.138.24.24                   │
│┌──────────────┐┌──────────────┐┌──────────────┐ │               │┌──────────────┐┌──────────────┐┌──────────────┐ │
││     ETCD     ││  kubernetes  ││  kubernetes  │ │               ││     ETCD     ││  kubernetes  ││  kubernetes  │ │
││              ││    master    ││     node     │ │               ││              ││    master    ││     node     │ │
│└──────────────┘└──────────────┘└──────────────┘ │               │└──────────────┘└──────────────┘└──────────────┘ │
└─────────────────────────────────────────────────┘               └─────────────────────────────────────────────────┘

```
在整个集群的搭建上我们规划采用四台HOST主机，具体如下

* Host-00: 对外部访问Kubernetes集群(目前只Proxy kube-apiserver 访问)进行反向代理负载均衡。对于负载均衡集群本身的HA后续文章我们将单独讨论。
* Host-01: ETCD Server 、Kubernetes Master, Kubernetes  Node
* Host-02: ETCD Server 、Kubernetes Master, Kubernetes  Node
* Host-03: ETCD Server 、Kubernetes Master, Kubernetes  Node

> Kubernetes Master: kube-apiserver, kube-controller-manager, kube-scheduler
> Kubernetes Node: kubelet, kube-proxy, Docker, Flannel or Calico

IP地址规划如下:
* Host-00: 10.138.232.140
* Host-01: 10.138.48.164
* Host-02: 10.138.232.252
* Host-03: 10.138.24.24

Host name地址规划如下:
* Host-00: node10
* Host-01: node00
* Host-02: node01
* Host-03: node02
请务必修改对应的host文件，否则会导致部署失败


在实际部署当中，可以根据需要将不同的服务部署在更多的Host里面。

### CA 必要工具安装

### CA 证书规划

我们对整个Kubernetes集群创建一套完全独立的证书进行TLS验证，
* 证书的规划直接和整个集群的各种服务紧密结合我们将根据不同服务来划分证书的生成方案
* Kubernetes 1.6以后已经采用RBAC模型来管理系统角色权限，在生成 Kubernetes 证书时我们将依赖Kubernetes RBAC模型来讨论
```
          ┌──────────────────┐          
          │ Cluster Root CA  │          
          └───┬─────────┬────┘          
              │         │               
┌─────────────▼────┐┌───▼──────────────┐
│   ETCD Root CA   ││Kubernetes Root CA│
└──────────────────┘└──────────────────┘
```
* 整个集群，我们设计一个 Cluster Root CA 根证书来作为整个集群所有子证书的签发依据
* Cluster Root CA 直接签发 ETCD Root CA 和 Kubernetes Root CA
* ETCD Root CA 将负责所有和ETCD 相关的Server Peer Client CA证书签发
* Kubernetes Root CA 将负责所有 Kubernetes集群(Master、Node)证书的签发

>注意，Kubernetes 集群很多组件严重依赖ETCD 都需要使用ETCD Client CA来进行ETCD 访问

生成脚本如下:
生成Cluster Root CA

```
cat > ../ca/cluster-root-ca-csr.json <<EOF
{
  "CN": "cluster-root-ca",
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

cfssl gencert -initca ../ca/cluster-root-ca-csr.json | cfssljson -bare ../ca/cluster-root-ca
```


生成 ETCD Root CA & kubernetes Root CA
```
cat > ../ca/cluster-etcd-kubernetes-root-ca-config.json <<EOF
{
  "signing":{
    "default":{
      "expiry":"43800h"
    },
    "profiles":{
      "etcd-root":{
        "expiry":"43800h",
        "usages":[
          "signing",
          "key encipherment",
          "server auth",
          "client auth"
        ]
      },
      "kubernetes-root":{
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
EOF

cat > ../ca/etcd-root-ca-csr.json <<EOF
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


cat > ../ca/kubernetes-root-ca-csr.json <<EOF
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
    -ca=../ca/cluster-root-ca.pem \
    -ca-key=../ca/cluster-root-ca-key.pem \
    -config=../ca/cluster-etcd-kubernetes-root-ca-config.json \
    -profile=etcd-root ../ca/etcd-root-ca-csr.json \
    | cfssljson -bare ../ca/etcd-root-ca

cfssl gencert \
    -ca=../ca/cluster-root-ca.pem \
    -ca-key=../ca/cluster-root-ca-key.pem \
    -config=../ca/cluster-etcd-kubernetes-root-ca-config.json \
    -profile=kubernetes-root ../ca/kubernetes-root-ca-csr.json \
    | cfssljson -bare ../ca/kubernetes-root-ca
```

ETCD CA 体系

```
                   ┌────────────────────┐                 
                   │       ETCD01       │                 
                   │ 10.138.48.164:2379 │                 
                   └─▲────────────────▲─┘                 
                 ┌───┴──┐         ┌───┴──┐                
                 │ peer │         │ peer │                
                 └───┬──┘         └───┬──┘                
┌────────────────────▼┐              ┌▼──────────────────┐
│       ETCD02        │   ┌──────┐   │      ETCD03       │
│ 10.138.232.252:2379 ◀───┤ peer ├───▶ 10.138.24.24:2379 │
│                     │   └──────┘   │                   │
└─────────────────────┘              └───────────────────┘

```
> 在三台host主机上部署ETCD集群，ETCD需要三个Server节点之间进行Peer通信。我们首先为ETCD server和 peer 分配CA

```
┌───────────────────────────────────────────────────────────┐    
│                       ETCD Root CA                        │    
└──────┬──────────────────────┬───────────────────────┬─────┘    
       │                      │                       │          
       │                      │                       │          
┌─────────▼──────────┐ ┌─────────▼──────────┐ ┌──────────▼─────────┐
│   ETCD Server CA   │ │   ETCD Server CA   │ │   ETCD Server CA   │
│   10.138.48.164    │ │   10.138.232.252   │ │    10.138.24.24    │
└────────────────────┘ └────────────────────┘ └────────────────────┘
```
首先通过ETCD Root CA为三个ETCD Server 分配 CA，此CA用于向ETCD Client提供ETCD Server合法性的认证


通过ETCD Root CA为ETCD 之间的Peer分配CA，此CA用于ETCD 各member之间进行提供合法性认证

```
           ┌─────────────────────────────────────────────┐          
           │                ETCD Root CA                 │          
           └────┬────────────────┬─────────────────┬─────┘          
┌───────────────▼────┐ ┌─────────▼──────────┐ ┌────▼───────────────┐
│    ETCD Peer CA    │ │    ETCD Peer CA    │ │    ETCD Peer CA    │
│   10.138.48.164    │ │   10.138.232.252   │ │    10.138.24.24    │
└────────────────────┘ └────────────────────┘ └────────────────────┘
```

通过ETCD Root CA签发 ETCD Client Parent CA，通过ETCD Client Parent CA，签发所有的ETCD client CA提供 ETCD Server 验证 Client 端合法性认证
```
                         ┌─────────────────────────────────────────────┐                            
                         │                ETCD Root CA                 │                            
                         └───────────────────────┬─────────────────────┘                            
   ┌─────────────────────────────────────────────▼──────────────────────────────────────────────┐   
   │                                   ETCD Client Parent CA                                    │   
   └─────┬───────────────────┬───────────────────┬───────────────────┬───────────────────┬──────┘   
┌────────▼─────────┐┌────────▼─────────┐┌────────▼─────────┐┌────────▼─────────┐┌────────▼─────────┐
│     Flannel      ││      Calico      ││    Kubernetes    ││     KubeDNS      ││  Other General   │
│  ETCD Client CA  ││  ETCD Client CA  ││  ETCD Client CA  ││  ETCD Client CA  ││  ETCD Client CA  │
└──────────────────┘└──────────────────┘└──────────────────┘└──────────────────┘└──────────────────┘

```
ETCD Server Peer Client CA生成脚本如下:

* ETCD  CA config json生成脚本
```
cat > ../ca/etcd-ca-config.json <<EOF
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
```

* ETCD Server CA 生成脚本
```
cat > ../ca/etcd-server-00-ca.json <<EOF
{
    "CN": "etcd-server-00",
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

cat > ../ca/etcd-server-01-ca.json <<EOF
{
    "CN": "etcd-server-01",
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

cat > ../ca/etcd-server-02-ca.json <<EOF
{
    "CN": "etcd-server-02",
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
    -ca=../ca/etcd-root-ca.pem \
    -ca-key=../ca/etcd-root-ca-key.pem \
    -config=../ca/etcd-ca-config.json \
    -profile=server ../ca/etcd-server-00-ca.json \
    | cfssljson -bare ../ca/etcd-server-00-ca

cfssl gencert \
    -ca=../ca/etcd-root-ca.pem \
    -ca-key=../ca/etcd-root-ca-key.pem \
    -config=../ca/etcd-ca-config.json \
    -profile=server ../ca/etcd-server-01-ca.json \
    | cfssljson -bare ../ca/etcd-server-01-ca

cfssl gencert \
    -ca=../ca/etcd-root-ca.pem \
    -ca-key=../ca/etcd-root-ca-key.pem \
    -config=../ca/etcd-ca-config.json \
    -profile=server ../ca/etcd-server-02-ca.json \
    | cfssljson -bare ../ca/etcd-server-02-ca

```

* ETCD Peer CA 生成脚本
```
cat > ../ca/etcd-peer-00-ca.json <<EOF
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

cat > ../ca/etcd-peer-01-ca.json <<EOF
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

cat > ../ca/etcd-peer-02-ca.json <<EOF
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
    -ca=../ca/etcd-root-ca.pem \
    -ca-key=../ca/etcd-root-ca-key.pem \
    -config=../ca/etcd-ca-config.json \
    -profile=peer ../ca/etcd-peer-00-ca.json \
    | cfssljson -bare ../ca/etcd-peer-00-ca

cfssl gencert \
    -ca=../ca/etcd-root-ca.pem \
    -ca-key=../ca/etcd-root-ca-key.pem \
    -config=../ca/etcd-ca-config.json \
    -profile=peer ../ca/etcd-peer-01-ca.json \
    | cfssljson -bare ../ca/etcd-peer-01-ca

cfssl gencert \
    -ca=../ca/etcd-root-ca.pem \
    -ca-key=../ca/etcd-root-ca-key.pem \
    -config=../ca/etcd-ca-config.json \
    -profile=peer ../ca/etcd-peer-02-ca.json \
    | cfssljson -bare ../ca/etcd-peer-02-ca

```


* ETCD Client CA 生成脚本
```
cat > ../ca/etcd-client-calico-ca.json <<EOF
{
    "CN": "etcd-client-calico",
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
    -ca=../ca/etcd-root-ca.pem \
    -ca-key=../ca/etcd-root-ca-key.pem \
    -config=../ca/etcd-ca-config.json \
    -profile=client ../ca/etcd-client-calico-ca.json \
    | cfssljson -bare ../ca/etcd-client-calico-ca

cat > ../ca/etcd-client-kubernetes-ca.json <<EOF
{
    "CN": "etcd-client-kubernetes",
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
    -ca=../ca/etcd-root-ca.pem \
    -ca-key=../ca/etcd-root-ca-key.pem \
    -config=../ca/etcd-ca-config.json \
    -profile=client ../ca/etcd-client-kubernetes-ca.json \
    | cfssljson -bare ../ca/etcd-client-kubernetes-ca

cat > ../ca/etcd-client-kubedns-ca.json <<EOF
{
    "CN": "etcd-client-kubedns",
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
    -ca=../ca/etcd-root-ca.pem \
    -ca-key=../ca/etcd-root-ca-key.pem \
    -config=../ca/etcd-ca-config.json \
    -profile=client ../ca/etcd-client-kubedns-ca.json \
    | cfssljson -bare ../ca/etcd-client-kubedns-ca

cat > ../ca/etcd-client-other-general-ca.json <<EOF
{
    "CN": "etcd-client-other-general",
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
    -ca=../ca/etcd-root-ca.pem \
    -ca-key=../ca/etcd-root-ca-key.pem \
    -config=../ca/etcd-ca-config.json \
    -profile=client ../ca/etcd-client-other-general-ca.json \
    | cfssljson -bare ../ca/etcd-client-other-general-ca
```

### 生成 Kubernetes 相关证书

#### 生成 Kubernetes kube-apiserver 证书
```
        ┌─────────────────────────────────────────────┐       
        │             Kubernetes Root CA              │       
        └─────┬───────────────┬────────────────┬──────┘       
              │               │                │              
┌─────────────▼────┐ ┌────────▼─────────┐ ┌────▼─────────────┐
│ Kube-apiserve CA │ │ Kube-apiserve CA │ │ Kube-apiserve CA │
│  10.138.48.164   │ │  10.138.232.252  │ │   10.138.24.24   │
└──────────────────┘ └──────────────────┘ └──────────────────┘
```
通过Kubernetes Root CA为 Kubernetes 的所有 Kube-apiserve 生成生成证书

生成脚本如下:
```
cat > ../ca/kube-apiserver-ca-config.json <<EOF
{
    "signing": {
        "default": {
            "expiry": "43800h"
        },
        "profiles": {
            "kube-apiserver": {
                "expiry": "43800h",
                "usages": [
                    "signing",
                    "key encipherment",
                    "server auth"
                ]
            }
        }
    }
}
EOF

cat > ../ca/kube-apiserver-00-ca.json <<EOF
{
    "CN": "kube-apiserver-00",
    "hosts": [
    "10.138.48.164",
    "kubernetes",
    "kubernetes.default",
    "kubernetes.default.svc",
    "kubernetes.default.svc.cluster",
    "kubernetes.default.svc.cluster.local",
    "10.138.232.140",
    "10.254.0.1"
    ],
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

cat > ../ca/kube-apiserver-01-ca.json <<EOF
{
    "CN": "kube-apiserver-01",
    "hosts": [
    "10.138.232.252",
    "kubernetes",
    "kubernetes.default",
    "kubernetes.default.svc",
    "kubernetes.default.svc.cluster",
    "kubernetes.default.svc.cluster.local",
    "10.138.232.140",
    "10.254.0.1"],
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

cat > ../ca/kube-apiserver-02-ca.json <<EOF
{
    "CN": "kube-apiserver-02",
    "hosts": [
    "10.138.24.24",
    "kubernetes",
    "kubernetes.default",
    "kubernetes.default.svc",
    "kubernetes.default.svc.cluster",
    "kubernetes.default.svc.cluster.local",
    "10.138.232.140",
    "10.254.0.1"],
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
    -ca=../ca/kubernetes-root-ca.pem \
    -ca-key=../ca/kubernetes-root-ca-key.pem \
    -config=../ca/kube-apiserver-ca-config.json \
    -profile=kube-apiserver ../ca/kube-apiserver-00-ca.json \
    | cfssljson -bare ../ca/kube-apiserver-00-ca

cfssl gencert \
    -ca=../ca/kubernetes-root-ca.pem \
    -ca-key=../ca/kubernetes-root-ca-key.pem \
    -config=../ca/kube-apiserver-ca-config.json \
    -profile=kube-apiserver ../ca/kube-apiserver-01-ca.json \
    | cfssljson -bare ../ca/kube-apiserver-01-ca

cfssl gencert \
    -ca=../ca/kubernetes-root-ca.pem \
    -ca-key=../ca/kubernetes-root-ca-key.pem \
    -config=../ca/kube-apiserver-ca-config.json \
    -profile=kube-apiserver ../ca/kube-apiserver-02-ca.json \
    | cfssljson -bare ../ca/kube-apiserver-02-ca

```
> "10.138.232.140" 为HAProxy IP


* Kube-apiserver 要通过HAProxy进行负载均衡，在每个 Kube-apiserver 的证书中需要包含 HAProxy 访问 Kube-apiserver。
* 这里我们没有考虑 proxy 本身的高可用，以及 proxy 的host 改变后，证书的处理问题
* CLUSTER_KUBERNETES_SVC_IP 是我们定义的 kubernetes 服务 IP (预分配，一般是 SERVICE_CIDR 中第一个IP)
* "kubernetes.default.svc.cluster.local" 等几个域名是 Kubernetes 集群内部使用的域名也要加入
* "10.254.0.1" 这个是和后面kube-apiserver 启动参数 '--service-cluster-ip-range' 紧密相关的ip地址通常是'--service-cluster-ip-range' 范围内的第一个ip地址。
* kubernetes.default.svc.cluster.local , service-cluster-ip-range, 等DNS和集群内部访问 kube-apiserver 相关的问题我们在后续文章中再讨论

#### 生成 Kubernetes RBAC CA

```
                        ┌─────────────────────────────────────────────┐                      
                        │             Kubernetes Root CA              │                      
                        └──────────────────────┬──────────────────────┘                      
               ┌───────────────────────────────▼────────────────────────────────┐            
               │                       Kubernetes RBAC CA                       │            
               └────────────────────────────────────────────────────────────────┘            
```
* 在kubernetes 1.6 中 RBAC 已经被全面引入，kube-controller-manager, kube-scheduler, kubelet, kubeproxy 组件也都有其对应的RBAC角色。
* 在采用TLS方式进行 组件间通信认证方式时，在kubernetes 中 RBAC 与 CA 的创建紧密相关，RBAC会使用CA 中的 "CN" 对应用户以及角色, 使用"O" 对应所在Group
* kubernetes 中 RBAC 的 Roles and Role Bindings 以及 ClusterRole and ClusterRoleBinding 关系 不在本文的详细说明范围内
* kubernetes RBAC 请参考 [kubernetes RBAC Docs](https://kubernetes.io/docs/admin/authorization/rbac/)
* kubernetes authorization 请参考 [kubernetes authorization Docs](https://kubernetes.io/docs/admin/authorization/)

生成脚本如下:
```
cat > ../ca/kubernetes-rbac-ca-config.json <<EOF
{
    "signing": {
        "default": {
            "expiry": "43800h"
        },
        "profiles": {
            "rbac": {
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

cat > ../ca/kubernetes-rbac-ca.json <<EOF
{
    "CN": "rbac",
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
    -ca=../ca/kubernetes-root-ca.pem \
    -ca-key=../ca/kubernetes-root-ca-key.pem \
    -config=../ca/kubernetes-rbac-ca-config.json \
    -profile=rbac ../ca/kubernetes-rbac-ca.json \
    | cfssljson -bare ../ca/kubernetes-rbac-ca
```


#### 生成 kube-controller-manager 的 CA 证书
```

               ┌────────────────────────────────────────────────────────────────┐            
               │                       Kubernetes RBAC CA                       │            
               └──────┬────────────────────────┬──────────────────────────┬─────┘            
 ┌────────────────────▼───────┐ ┌──────────────▼─────────────┐ ┌──────────▼─────────────────┐
 │ kube-controller-manager CA │ │ kube-controller-manager CA │ │ kube-controller-manager CA │
 │       10.138.48.164        │ │       10.138.232.252       │ │        10.138.24.24        │
 └────────────────────────────┘ └────────────────────────────┘ └────────────────────────────┘
```

* kube-controller-manager 的证书实际上是通过 CA 定义RBAC角色赋予组件(kube-controller-manager)对应权限
* kube-apiserver 将提取证书中"CN"作为客户端的用户名，这里是system:kube-controller-manager(系统预置)
* kube-apiserver 预定义的 RBAC Default ClusterRoleBindings 将 system:kube-controller-manager 用户与 system:kube-controller-manager 角色绑定。
* kubernetes RBAC 关于组建的Docs 参考: [kubernetes authorization Docs-Core Component Roles](https://kubernetes.io/docs/admin/authorization/rbac/#core-component-roles)


#### 生成 kube-scheduler 的 CA 证书
```
               ┌────────────────────────────────────────────────────────────────┐            
               │                       Kubernetes RBAC CA                       │            
               └──────┬────────────────────────┬──────────────────────────┬─────┘            
                      │                        │                          │                  
 ┌────────────────────▼───────┐ ┌──────────────▼─────────────┐ ┌──────────▼─────────────────┐
 │     kube-scheduler CA      │ │     kube-scheduler CA      │ │     kube-scheduler CA      │
 │       10.138.48.164        │ │       10.138.232.252       │ │        10.138.24.24        │
 └────────────────────────────┘ └────────────────────────────┘ └────────────────────────────┘
```
* kube-scheduler 的证书实际上是通过 CA 定义RBAC角色赋予组件(kube-scheduler)对应权限
* kube-apiserver 将提取证书中"CN"作为客户端的用户名，这里是system:kube-scheduler(系统预置)
* kube-apiserver 预定义的 RBAC Default ClusterRoleBindings 将 system:kube-scheduler 用户与 system:kube-scheduler 角色绑定。
* kubernetes RBAC 关于组建的Docs 参考: [kubernetes authorization Docs-Core Component Roles](https://kubernetes.io/docs/admin/authorization/rbac/#core-component-roles)

#### 生成 kubelet 的 CA 证书
```
               ┌────────────────────────────────────────────────────────────────┐            
               │                       Kubernetes RBAC CA                       │            
               └─────┬────────────────────────┬──────────────────────────┬──────┘            
                     │                        │                          │                   
┌────────────────────▼───────┐ ┌──────────────▼─────────────┐ ┌──────────▼─────────────────┐
│   kube-kubelet(node) CA    │ │   kube-kubelet(node) CA    │ │   kube-kubelet(node) CA    │
│       10.138.48.164        │ │       10.138.232.252       │ │        10.138.24.24        │
└────────────────────────────┘ └────────────────────────────┘ └────────────────────────────┘
```
* kubelet 的证书实际上是通过 CA 定义RBAC角色赋予组件(system:nodes)对应权限
* kube-apiserver 将提取证书中"CN"作为客户端的用户名，这里是system:node:<nodename>(系统预置)
* kube-apiserver 预定义的 RBAC 使用的 ClusterRoleBindings system:nodes 将用户 system:nodes 群组(注意 这里与其他的组件不同是group 不是 user)与 ClusterRole system:node 绑定。
* kubernetes RBAC 关于组建的Docs 参考: [kubernetes authorization Docs-Core Component Roles](https://kubernetes.io/docs/admin/authorization/rbac/#core-component-roles)
* Kubernetes 1.7 已经建议使用 Node authorizer 方式来进行来进行每个Node 节点的 kubelet 授权, 但目前此功能还没有尝试，在这里我们还是使用传统的system:node 方式进行配置
* Kubernetes 1.8 按照官方说法 将开始用Node authorizer 方式作为默认配置，我们会及时跟进
* kubernetes 1.7 Node authorizer 具体官方说明请参考  [kubernetes authorization Docs-Using Node Authorization](https://kubernetes.io/docs/admin/authorization/node/)


#### 生成 kubeproxy 的 CA 证书
```
               ┌────────────────────────────────────────────────────────────────┐            
               │                       Kubernetes RBAC CA                       │            
               └─────┬────────────────────────┬──────────────────────────┬──────┘            
┌────────────────────▼───────┐ ┌──────────────▼─────────────┐ ┌──────────▼─────────────────┐
│     kube-kubeproxy CA      │ │     kube-kubeproxy CA      │ │     kube-kubeproxy CA      │
│       10.138.48.164        │ │       10.138.232.252       │ │        10.138.24.24        │
└────────────────────────────┘ └────────────────────────────┘ └────────────────────────────┘
```

* kubeproxy 的证书实际上是通过 CA 定义RBAC角色赋予组件(system:kube-proxy)对应权限
* kube-apiserver 将提取证书中"CN"作为客户端的用户名，这里是system:kube-proxy(系统预置)
* kube-apiserver 预定义的 RBAC Default ClusterRoleBindings 将 system:kube-proxy 用户与 system:node-proxier 角色绑定。
* system:node-proxier具有kube-proxy组件访问ApiServer的相关权限。
* kubernetes RBAC 关于组建的Docs 参考: [kubernetes authorization Docs-Core Component Roles](https://kubernetes.io/docs/admin/authorization/rbac/#core-component-roles)

CN 指定该证书的 User为 system:kube-proxy。Kubernetes RBAC定义了ClusterRoleBinding将system:kube-proxy用户与system:node-proxier 角色绑定。system:node-proxier具有kube-proxy组件访问ApiServer的相关权限。


生成 RBAC core component roles 所需的证书:

* 配置 RBAC core component roles CA 对应 config json 文件
```
cat > ../ca/kubernetes-rbac-core-component-roles-ca-config.json <<EOF
{
    "signing": {
        "default": {
            "expiry": "43800h"
        },
        "profiles": {
            "kube-controller-manager": {
                "expiry": "43800h",
                "usages": [
                    "signing",
                    "key encipherment",
                    "client auth"
                ]
            },
            "kube-scheduler": {
                "expiry": "43800h",
                "usages": [
                    "signing",
                    "key encipherment",
                    "client auth"
                ]
            },
            "kubelet-node": {
                "expiry": "43800h",
                "usages": [
                    "signing",
                    "key encipherment",
                    "client auth"
                ]
            },
            "kube-proxy": {
                "expiry": "43800h",
                "usages": [
                    "signing",
                    "key encipherment",
                    "client auth"
                ]
            }
        }
    }
}
EOF
```

* 配置 RBAC kube-controller-manager 对应 CA 文件
```
#---rbac-kube-controller-manager-00
cat > ../ca/kubernetes-rbac-kube-controller-manager-00-ca.json <<EOF
{
    "CN": "system:kube-controller-manager",
    "hosts": [
        "10.138.48.164"
    ],
    "key": {
        "algo": "rsa",
        "size": 2048
    },
    "names": [
        {
          "C": "CN",
          "ST": "BeiJing",
          "L": "BeiJing",
          "O": "system:kube-controller-manager",
          "OU": "System"
        }
    ]
}
EOF

cfssl gencert \
    -ca=../ca/kubernetes-rbac-ca.pem \
    -ca-key=../ca/kubernetes-rbac-ca-key.pem \
    -config=../ca/kubernetes-rbac-core-component-roles-ca-config.json \
    -profile=kube-controller-manager ../ca/kubernetes-rbac-kube-controller-manager-00-ca.json \
    | cfssljson -bare ../ca/kubernetes-rbac-kube-controller-manager-00-ca

#---rbac-kube-controller-manager-01
cat > ../ca/kubernetes-rbac-kube-controller-manager-01-ca.json <<EOF
{
    "CN": "system:kube-controller-manager",
    "hosts": [
        "10.138.232.252"
    ],
    "key": {
        "algo": "rsa",
        "size": 2048
    },
    "names": [
        {
          "C": "CN",
          "ST": "BeiJing",
          "L": "BeiJing",
          "O": "system:kube-controller-manager",
          "OU": "System"
        }
    ]
}
EOF

cfssl gencert \
    -ca=../ca/kubernetes-rbac-ca.pem \
    -ca-key=../ca/kubernetes-rbac-ca-key.pem \
    -config=../ca/kubernetes-rbac-core-component-roles-ca-config.json \
    -profile=kube-controller-manager ../ca/kubernetes-rbac-kube-controller-manager-01-ca.json \
    | cfssljson -bare ../ca/kubernetes-rbac-kube-controller-manager-01-ca

#---rbac-kube-controller-manager-02
cat > ../ca/kubernetes-rbac-kube-controller-manager-02-ca.json <<EOF
{
    "CN": "system:kube-controller-manager",
    "hosts": [
        "10.138.24.24"
    ],
    "key": {
        "algo": "rsa",
        "size": 2048
    },
    "names": [
        {
          "C": "CN",
          "ST": "BeiJing",
          "L": "BeiJing",
          "O": "system:kube-controller-manager",
          "OU": "System"
        }
    ]
}
EOF

cfssl gencert \
    -ca=../ca/kubernetes-rbac-ca.pem \
    -ca-key=../ca/kubernetes-rbac-ca-key.pem \
    -config=../ca/kubernetes-rbac-core-component-roles-ca-config.json \
    -profile=kube-controller-manager ../ca/kubernetes-rbac-kube-controller-manager-02-ca.json \
    | cfssljson -bare ../ca/kubernetes-rbac-kube-controller-manager-02-ca

```
* 配置 RBAC kube-scheduler 对应 CA 文件
```

cat > ../ca/kubernetes-rbac-kube-scheduler-00-ca.json <<EOF
{
    "CN": "system:kube-scheduler",
    "hosts": [
        "10.138.48.164"
    ],
    "key": {
        "algo": "rsa",
        "size": 2048
    },
    "names": [
        {
          "C": "CN",
          "ST": "BeiJing",
          "L": "BeiJing",
          "O": "system:kube-scheduler",
          "OU": "System"
        }
    ]
}
EOF

cfssl gencert \
    -ca=../ca/kubernetes-rbac-ca.pem \
    -ca-key=../ca/kubernetes-rbac-ca-key.pem \
    -config=../ca/kubernetes-rbac-core-component-roles-ca-config.json \
    -profile=kube-scheduler ../ca/kubernetes-rbac-kube-scheduler-00-ca.json \
    | cfssljson -bare ../ca/kubernetes-rbac-kube-scheduler-00-ca


#---
cat > ../ca/kubernetes-rbac-kube-scheduler-01-ca.json <<EOF
{
    "CN": "system:kube-scheduler",
    "hosts": [
        "10.138.232.252"
    ],
    "key": {
        "algo": "rsa",
        "size": 2048
    },
    "names": [
        {
          "C": "CN",
          "ST": "BeiJing",
          "L": "BeiJing",
          "O": "system:kube-scheduler",
          "OU": "System"
        }
    ]
}
EOF

cfssl gencert \
    -ca=../ca/kubernetes-rbac-ca.pem \
    -ca-key=../ca/kubernetes-rbac-ca-key.pem \
    -config=../ca/kubernetes-rbac-core-component-roles-ca-config.json \
    -profile=kube-scheduler ../ca/kubernetes-rbac-kube-scheduler-01-ca.json \
    | cfssljson -bare ../ca/kubernetes-rbac-kube-scheduler-01-ca
#---
cat > ../ca/kubernetes-rbac-kube-scheduler-02-ca.json <<EOF
{
    "CN": "system:kube-scheduler",
    "hosts": [
        "10.138.24.24"
    ],
    "key": {
        "algo": "rsa",
        "size": 2048
    },
    "names": [
        {
          "C": "CN",
          "ST": "BeiJing",
          "L": "BeiJing",
          "O": "system:kube-scheduler",
          "OU": "System"
        }
    ]
}
EOF

cfssl gencert \
    -ca=../ca/kubernetes-rbac-ca.pem \
    -ca-key=../ca/kubernetes-rbac-ca-key.pem \
    -config=../ca/kubernetes-rbac-core-component-roles-ca-config.json \
    -profile=kube-scheduler ../ca/kubernetes-rbac-kube-scheduler-02-ca.json \
    | cfssljson -bare ../ca/kubernetes-rbac-kube-scheduler-02-ca

```
* 配置 RBAC kubelet 在不同 node 的对应 CA 文件
```
cat > ../ca/kubernetes-rbac-kubelet-node-00-ca.json <<EOF
{
    "CN": "system:node:node00",
    "hosts": [
        "10.138.48.164"
    ],
    "key": {
        "algo": "rsa",
        "size": 2048
    },
    "names": [
        {
          "C": "CN",
          "ST": "BeiJing",
          "L": "BeiJing",
          "O": "system:nodes",
          "OU": "System"
        }
    ]
}
EOF

cfssl gencert \
    -ca=../ca/kubernetes-rbac-ca.pem \
    -ca-key=../ca/kubernetes-rbac-ca-key.pem \
    -config=../ca/kubernetes-rbac-core-component-roles-ca-config.json \
    -profile=kubelet-node ../ca/kubernetes-rbac-kubelet-node-00-ca.json \
    | cfssljson -bare ../ca/kubernetes-rbac-kubelet-node-00-ca
#---
cat > ../ca/kubernetes-rbac-kubelet-node-01-ca.json <<EOF
{
    "CN": "system:node:node01",
    "hosts": [
        "10.138.232.252"
    ],
    "key": {
        "algo": "rsa",
        "size": 2048
    },
    "names": [
        {
          "C": "CN",
          "ST": "BeiJing",
          "L": "BeiJing",
          "O": "system:nodes",
          "OU": "System"
        }
    ]
}
EOF

cfssl gencert \
    -ca=../ca/kubernetes-rbac-ca.pem \
    -ca-key=../ca/kubernetes-rbac-ca-key.pem \
    -config=../ca/kubernetes-rbac-core-component-roles-ca-config.json \
    -profile=kubelet-node ../ca/kubernetes-rbac-kubelet-node-01-ca.json \
    | cfssljson -bare ../ca/kubernetes-rbac-kubelet-node-01-ca
#---
cat > ../ca/kubernetes-rbac-kubelet-node-02-ca.json <<EOF
{
    "CN": "system:node:node02",
    "hosts": [
        "10.138.24.24"
    ],
    "key": {
        "algo": "rsa",
        "size": 2048
    },
    "names": [
        {
          "C": "CN",
          "ST": "BeiJing",
          "L": "BeiJing",
          "O": "system:nodes",
          "OU": "System"
        }
    ]
}
EOF

cfssl gencert \
    -ca=../ca/kubernetes-rbac-ca.pem \
    -ca-key=../ca/kubernetes-rbac-ca-key.pem \
    -config=../ca/kubernetes-rbac-core-component-roles-ca-config.json \
    -profile=kubelet-node ../ca/kubernetes-rbac-kubelet-node-02-ca.json \
    | cfssljson -bare ../ca/kubernetes-rbac-kubelet-node-02-ca

```
* 配置 RBAC kube-proxy 在不同 node 的对应 CA 文件
```


cat > ../ca/kubernetes-rbac-kube-proxy-00-ca.json <<EOF
{
    "CN": "system:kube-proxy",
    "hosts": [
        "10.138.48.164"
    ],
    "key": {
        "algo": "rsa",
        "size": 2048
    },
    "names": [
        {
          "C": "CN",
          "ST": "BeiJing",
          "L": "BeiJing",
          "O": "system:kube-proxy",
          "OU": "System"
        }
    ]
}
EOF

cfssl gencert \
    -ca=../ca/kubernetes-rbac-ca.pem \
    -ca-key=../ca/kubernetes-rbac-ca-key.pem \
    -config=../ca/kubernetes-rbac-core-component-roles-ca-config.json \
    -profile=kubelet-node ../ca/kubernetes-rbac-kube-proxy-00-ca.json \
    | cfssljson -bare ../ca/kubernetes-rbac-kube-proxy-00-ca
#---
cat > ../ca/kubernetes-rbac-kube-proxy-01-ca.json <<EOF
{
    "CN": "system:kube-proxy",
    "hosts": [
        "10.138.232.252"
    ],
    "key": {
        "algo": "rsa",
        "size": 2048
    },
    "names": [
        {
          "C": "CN",
          "ST": "BeiJing",
          "L": "BeiJing",
          "O": "system:kube-proxy",
          "OU": "System"
        }
    ]
}
EOF

cfssl gencert \
    -ca=../ca/kubernetes-rbac-ca.pem \
    -ca-key=../ca/kubernetes-rbac-ca-key.pem \
    -config=../ca/kubernetes-rbac-core-component-roles-ca-config.json \
    -profile=kubelet-node ../ca/kubernetes-rbac-kube-proxy-01-ca.json \
    | cfssljson -bare ../ca/kubernetes-rbac-kube-proxy-01-ca

#---
cat > ../ca/kubernetes-rbac-kube-proxy-02-ca.json <<EOF
{
    "CN": "system:kube-proxy",
    "hosts": [
        "10.138.24.24"
    ],
    "key": {
        "algo": "rsa",
        "size": 2048
    },
    "names": [
        {
          "C": "CN",
          "ST": "BeiJing",
          "L": "BeiJing",
          "O": "system:kube-proxy",
          "OU": "System"
        }
    ]
}
EOF

cfssl gencert \
    -ca=../ca/kubernetes-rbac-ca.pem \
    -ca-key=../ca/kubernetes-rbac-ca-key.pem \
    -config=../ca/kubernetes-rbac-core-component-roles-ca-config.json \
    -profile=kubelet-node ../ca/kubernetes-rbac-kube-proxy-02-ca.json \
    | cfssljson -bare ../ca/kubernetes-rbac-kube-proxy-02-ca
#---


```


### ETCD 部署方式规划
```
                       ┌────────────────────────────────────────────┐                       
                       │┌───────────┐┌────────────────┐┌───────────┐│                       
                       ││ETCD-getway││ETCD-gRPC-Proxy ││ETCD-Proxy ││                       
                       │└───────────┘└────────────────┘└───────────┘│                       
                       │              ┌──────────────┐              │                       
                       │              │    ETCD00    │              │                       
                       │              └──────────────┘              │                       
                       └────────────────────────────────────────────┘                       
┌────────────────────────────────────────────┐┌────────────────────────────────────────────┐
│┌───────────┐┌────────────────┐┌───────────┐││┌───────────┐┌────────────────┐┌───────────┐│
││ETCD-getway││ETCD-gRPC-Proxy ││ETCD-Proxy ││││ETCD-getway││ETCD-gRPC-Proxy ││ETCD-Proxy ││
│└───────────┘└────────────────┘└───────────┘││└───────────┘└────────────────┘└───────────┘│
│              ┌──────────────┐              ││              ┌──────────────┐              │
│              │    ETCD00    │              ││              │    ETCD00    │              │
│              └──────────────┘              ││              └──────────────┘              │
└────────────────────────────────────────────┘└────────────────────────────────────────────┘

```
ETCD的集群部署中为了提高HA能力，官方建议采用通过proxy的方式来进行，ETCDv3 提供了三种Proxy当接入方式:
* 1 ETCD-Proxy 是对原有v2(http/json)的支持，目前Flannel在v0.8.x 还没有对ETCDv3 进行支持，如果容器网络采用Flannel，则需要部署ETCD-Proxy。
* 2 ETCD-gateway  是一个ETCDv3开始提供的 TCP proxy。同时支持v2和v3协议，提供简单的循环策略进行ETCD集群的服务器节点访问。其他高级的加权处理等还没有实现
* 3 ETCD-gRPC-Proxy 这是现在官方最为推荐的Proxy方式。gRPC-Proxy是在gRPC层（L7）上运行的无状态的etcd反向代理。可以水平扩展，并且支持合并API请求等。gRPC-Proxy会在后端多个ETCD服务节点选择一个进行使用，该服务节点会收到gRPC-Proxy所有的服务请求。当gRPC-Proxy选择的节点失效后，会自动选择其他节点


###ETCD CA 布置规划
```
┌────────────────────────────────────────────────────────────────────────────────────────────────────┐
│┌──────────────────┐┌──────────────────┐┌──────────────────┐┌──────────────────┐┌──────────────────┐│
││                  ││                  ││                  ││                  ││                  ││
││  kube-apiserver  ││     Flannel      ││      Calico      ││     KubeDNS      ││      Other       ││
││  ETCD Client CA  ││  ETCD Client CA  ││  ETCD Client CA  ││  ETCD Client CA  ││  ETCD Client CA  ││
││                  ││                  ││                  ││                  ││                  ││
│└──────────────────┘└──────────────────┘└──────────────────┘└──────────────────┘└──────────────────┘│
└────────────────────────────────────────────────────────────────────────────────────────────────────┘
                                                   ▲                                                  
                                 ┌─────────────────┼─────────────────┐                                
                                 │                 │                 │                                
                         ┌──────────────┐┌──────────────────┐┌──────────────┐                         
                       ┌─┤ ETCD-gateway ├┤ ETCD-gRPC-Proxy  ├┤  ETCD-Proxy  ├─┐                       
                       │ │     1-n      ││       1-n        ││     1-n      │ │                       
                       │ └──────────────┘└──────────────────┘└──────────────┘ │                       
                       │┌────────────────┐┌────────────────┐┌────────────────┐│                       
                       ││ ETCD-Server-00 ││ ETCD-Server-00 ││ ETCD-Server-00 ││                       
                       ││ Server TLS CA  ││ Server TLS CA  ││ Server TLS CA  ││                       
                       ││  Peer TLS CA   ││  Peer TLS CA   ││  Peer TLS CA   ││                       
                       │└────────────────┘└────────────────┘└────────────────┘│                       
                       │                   ETCD TLS Cluster                   │                       
                       └──────────────────────────────────────────────────────┘                       
```
在部署ETCD集群时启用TLS机制，需要的和ETCD相关的证书如下：
* 每个ETCD 服务器节点都使用相同的Server TLS CA，不区分Server
* 每个ETCD 服务器节点都使用自己的Peer TLS CA，区分不同的Peer
* 其他组件访问 ETCD集群都使用通过ETCD root CA 签发的ETCD Client CA 表明自己的身份
* ETCD-gateway ETCD-gRPC-Proxy ETCD-Proxy 是否可以不配置证书 通过Client CA 进行proxy 需要验证


需要验证 Flannel 是否可以通过 ETCD-getway访问 ETCD集群(开启v2支持)，如果不可以只能使用ETCD-Proxy

```

                       ┌──────────────┐                                                         ┌──────────────┐                       
                       │  Flannel &   │                                                         │  Flannel &   │                       
                       │    Other     │                                                         │    Other     │                       
                       │ Only support │                                                         │ Only support │                       
                       │ ETCD V2 API  │                                                         │ ETCD V2 API  │                       
                       └───────▲──────┘                                                         └───────▲──────┘                       
                               │                                                                        │                              
         ┌─────────────────────┼─────────────────────┐                            ┌─────────────────────┼─────────────────────┐        
         │                     │                     │                            │                     │                     │        
┌────────┴───────┐    ┌────────┴───────┐    ┌────────┴───────┐           ┌────────┴───────┐    ┌────────┴───────┐    ┌────────┴───────┐
│┌──────────────┐│    │┌──────────────┐│    │┌──────────────┐│           │┌──────────────┐│    │┌──────────────┐│    │┌──────────────┐│
││ ETCD-getway  ││    ││ ETCD-getway  ││    ││ ETCD-getway  ││           ││  ETCD-Proxy  ││    ││  ETCD-Proxy  ││    ││  ETCD-Proxy  ││
│└──────────────┘│    │└──────────────┘│    │└──────────────┘│           │└──────────────┘│    │└──────────────┘│    │└──────────────┘│
│┌──────────────┐│    │┌──────────────┐│    │┌──────────────┐│           │┌──────────────┐│    │┌──────────────┐│    │┌──────────────┐│
││    ETCD00    ││    ││    ETCD00    ││    ││    ETCD00    ││           ││    ETCD00    ││    ││    ETCD00    ││    ││    ETCD00    ││
││  Enable V2   ││    ││  Enable V2   ││    ││  Enable V2   ││           ││  Enable V2   ││    ││  Enable V2   ││    ││  Enable V2   ││
│└──────────────┘│    │└──────────────┘│    │└──────────────┘│           │└──────────────┘│    │└──────────────┘│    │└──────────────┘│
└────────────────┘    └────────────────┘    └────────────────┘           └────────────────┘    └────────────────┘    └────────────────┘



```


所有其他支持ETCDv3的组件通过ETCD-gRPC-Proxy 访问
```
                   ┌─────────────────────────────────┐                 
                   │┌──────────────┐ ┌──────────────┐│                 
                   ││kube-apiserver│ │    Calico    ││                 
                   ││ ETCD V3 API  │ │ ETCD V3 API  ││                 
                   │└──────────────┘ └──────────────┘│                 
                   │┌──────────────┐ ┌──────────────┐│                 
                   ││   KubeDNS    │ │    Other     ││                 
                   ││ ETCD V3 API  │ │ ETCD V3 API  ││                 
                   │└──────────────┘ └──────────────┘│                 
                   └────────────────▲────────────────┘                 
                                    │                                  
           ┌────────────────────────┼───────────────────────┐          
           │                        │                       │          
┌──────────┴─────────┐   ┌──────────┴─────────┐  ┌──────────┴─────────┐
│┌──────────────────┐│   │┌──────────────────┐│  │┌──────────────────┐│
││ ETCD-gRPC-Proxy  ││   ││ ETCD-gRPC-Proxy  ││  ││ ETCD-gRPC-Proxy  ││
│└──────────────────┘│   │└──────────────────┘│  │└──────────────────┘│
│  ┌──────────────┐  │   │ ┌──────────────┐   │  │  ┌──────────────┐  │
│  │    ETCD00    │  │   │ │    ETCD00    │   │  │  │    ETCD00    │  │
│  └──────────────┘  │   │ └──────────────┘   │  │  └──────────────┘  │
└────────────────────┘   └────────────────────┘  └────────────────────┘

```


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

规划以下集群 相关配置：

```
# TLS Bootstrapping 使用的 Token，可以使用命令 head -c 16 /dev/urandom | od -An -t x | tr -d ' ' 生成
BOOTSTRAP_TOKEN="dec0ac166ff2dbf8eab068ca47decaa4"

# 建议用 未用的网段 来定义服务网段和 Pod 网段 (需要进一步细化 服务网段、POD网段、外部访问之间的关系)

# 服务网段 (Service CIDR），部署前路由不可达，部署后集群内使用 IP:Port 可达
SERVICE_CIDR="10.254.0.0/16"

# POD 网段 (Cluster CIDR），部署前路由不可达，**部署后**路由可达 (网络插件 保证)
CLUSTER_CIDR="172.30.0.0/16"

# 服务端口范围 (NodePort Range)
NODE_PORT_RANGE="8400-9000"

# etcd 集群服务地址列表 (配置ETCD集群、ETCD自身的gRPC代理，HAProxy代理，ETCD集群外部一律通过HAProxy访问)
# ETCD_ENDPOINTS="https://10.138.48.164:2379,https://10.138.232.252:2379,https://10.138.24.24:2379"
ETCD_ENDPOINTS="https://10.138.232.140:19999"


# kubernetes 网络配置前缀
NETWORK_PLUGIN_ETCD_PREFIX="/kubernetes/network"

# kubernetes 服务 IP (预分配，一般是 SERVICE_CIDR 中第一个IP)
CLUSTER_KUBERNETES_SVC_IP="10.254.0.1"

# 集群 DNS 服务 IP (从 SERVICE_CIDR 中预分配)
CLUSTER_DNS_SVC_IP="10.254.0.2"
# 集群 DNS 域名
CLUSTER_DNS_DOMAIN="cluster.local."
```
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
### 2.1 使用CFSSL 创建所有CA证书

> cfssl 生成初始根证书 需要配置 CSR json文件。
通过初始根证书生成其他子证书通常是通过子证书profile config json文件和子证书 CSR 配置 json文件来定义

#### 创建整个集群的root证书
```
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
```
#### 创建ETCD和kubernetes各自的二层root证书profile config json
```
cat > ./root-ca/root-ca-config.json <<EOF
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
EOF
```
* root-ca-config：可以定义多个 profiles，分别指定不同的过期时间、使用场景等参数；后续在签名证书时使用某个 profile；
* signing：表示该证书可用于签名其它证书；生成的 ca.pem 证书中 CA=TRUE；
* server auth：表示 client 可以用该 CA 对 server 提供的证书进行验证；
* client auth：表示 server 可以用该 CA 对 client 提供的证书进行验证；

* PS:
  * server auth & client auth 就是我们后面进行TLS 双向认证的基础
  * 在这里只配置 ETCD和kubernetes各自的二级root证书的相关profile，后续的步骤中我们还会使用ETCD和kubernetes相关的二级根证书配合其他profile config json和CSR json来创建不同的子证书。

#### 创建ETCD证书
生成etcd root ca csr 证书
```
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
    -config=./root-ca-config.json \
    -profile=etcd ./etcd-ca/etcd-root-ca-csr.json \
    | cfssljson -bare ./etcd-ca/etcd-root-ca
```
##### 创建ETCD 所有证书的profile config json
```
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
```

##### 创建ETCD Server端证书
```
cat > ./etcd-ca/etcd-server-ca.json <<EOF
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
    -config=./etcd-ca/etcd-ca-config.json \
    -profile=etcd-server ./etcd-ca/etcd-server-ca.json \
    | cfssljson -bare ./etcd-ca/etcd-server-ca
```
"hosts": ["10.138.48.164","10.138.232.252","10.138.24.24"] 此KV配置所有ETCD server 节点的IP or 域名，此证书将应用在所有ETCD Server节点
##### 创建ETCD Client端证书
创建ETCD Client端基础证书
```
cat > ./etcd-ca/etcd-client-ca.json <<EOF
{
    "CN": "etcd-client",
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
    -config=./etcd-ca/etcd-ca-config.json \
    -profile=etcd-server ./etcd-ca/etcd-client-ca.json \
    | cfssljson -bare ./etcd-ca/etcd-client-ca
```
创建不同组件使用的ETCD Client端证书config profile json
```
cat > ./etcd-ca/etcd-ca-client-config.json <<EOF
{
    "signing": {
        "default": {
            "expiry": "43800h"
        },
        "profiles": {
            "flannel": {
                "expiry": "43800h",
                "usages": [
                    "signing",
                    "key encipherment",
                    "client auth"
                ]
            },
            "calico": {
                "expiry": "43800h",
                "usages": [
                    "signing",
                    "key encipherment",
                    "client auth"
                ]
            },
            "kubernetes": {
                "expiry": "43800h",
                "usages": [
                    "signing",
                    "key encipherment",
                    "client auth"
                ]
            },
            "kubedns": {
                "expiry": "43800h",
                "usages": [
                    "signing",
                    "key encipherment",
                    "client auth"
                ]
            }
        }
    }
}
EOF
```
创建flannel组件使用的ETCD Client端证书
```
cat > ./etcd-ca/etcd-client-flannel-ca.json <<EOF
{
    "CN": "etcd-client-flannel",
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
    -ca=./etcd-ca/etcd-client-ca.pem \
    -ca-key=./etcd-ca/etcd-client-ca-key.pem \
    -config=./etcd-ca/etcd-ca-client-config.json \
    -profile=flannel ./etcd-ca/etcd-client-flannel-ca.json \
    | cfssljson -bare ./etcd-ca/etcd-client-flannel-ca
```

创建 calico 组件使用的ETCD Client端证书
```
cat > ./etcd-ca/etcd-client-calico-ca.json <<EOF
{
    "CN": "etcd-client-calico",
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
    -ca=./etcd-ca/etcd-client-ca.pem \
    -ca-key=./etcd-ca/etcd-client-ca-key.pem \
    -config=./etcd-ca/etcd-ca-client-config.json \
    -profile=calico ./etcd-ca/etcd-client-calico-ca.json \
    | cfssljson -bare ./etcd-ca/etcd-client-calico-ca
```

创建 kubernetes 组件使用的ETCD Client端证书
```
cat > ./etcd-ca/etcd-client-kubernetes-ca.json <<EOF
{
    "CN": "etcd-client-kubernetes",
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
    -ca=./etcd-ca/etcd-client-ca.pem \
    -ca-key=./etcd-ca/etcd-client-ca-key.pem \
    -config=./etcd-ca/etcd-ca-client-config.json \
    -profile=kubernetes ./etcd-ca/etcd-client-kubernetes-ca.json \
    | cfssljson -bare ./etcd-ca/etcd-client-kubernetes-ca
```

创建 kubernetes 组件使用的ETCD Client端证书
```
cat > ./etcd-ca/etcd-client-kubedns-ca.json <<EOF
{
    "CN": "etcd-client-kubedns",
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
    -ca=./etcd-ca/etcd-client-ca.pem \
    -ca-key=./etcd-ca/etcd-client-ca-key.pem \
    -config=./etcd-ca/etcd-ca-client-config.json \
    -profile=kubedns ./etcd-ca/etcd-client-kubedns-ca.json \
    | cfssljson -bare ./etcd-ca/etcd-client-kubedns-ca
```

##### 创建ETCD Peer证书
创建Node00 节点 ETCD Peer证书
```
cat > ./etcd-ca/etcd-peer-00-ca.json <<EOF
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
    -config=./etcd-ca/etcd-ca-config.json \
    -profile=peer ./etcd-ca/etcd-peer-00-ca.json \
    | cfssljson -bare ./etcd-ca/etcd-peer-00-ca
```
创建Node01 节点 ETCD Peer证书
```
cat > ./etcd-ca/etcd-peer-01-ca.json <<EOF
{
    "CN": "etcd-peer-00",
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
    -config=./etcd-ca/etcd-ca-config.json \
    -profile=peer ./etcd-ca/etcd-peer-01-ca.json \
    | cfssljson -bare ./etcd-ca/etcd-peer-01-ca
```

创建Node02 节点 ETCD Peer证书
```
cat > ./etcd-ca/etcd-peer-02-ca.json <<EOF
{
    "CN": "etcd-peer-00",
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
    -config=./etcd-ca/etcd-ca-config.json \
    -profile=peer ./etcd-ca/etcd-peer-02-ca.json \
    | cfssljson -bare ./etcd-ca/etcd-peer-02-ca
```
#### 创建Kubernetes证书
生成kubernetes root ca csr 证书

```
cat > ./kubernetes-ca/kubernetes-root-ca.json <<EOF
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
    -config=./root-ca-config.json \
    -profile=kubernetes ./kubernetes-ca/kubernetes-root-ca.json \
    | cfssljson -bare ./kubernetes-ca/kubernetes-root-ca
```

配置Kubernetes 组件所用证书的profile config json
```
cat > ./kubernetes-ca/kubernetes-ca-config.json <<EOF
{
    "signing": {
        "default": {
            "expiry": "43800h"
        },
        "profiles": {
            "api-server": {
                "expiry": "43800h",
                "usages": [
                    "signing",
                    "key encipherment",
                    "server auth",
                    "client auth"
                ]
            },
            "controller-manager": {
                "expiry": "43800h",
                "usages": [
                    "signing",
                    "key encipherment",
                    "client auth"
                ]
            },
            "scheduler": {
                "expiry": "43800h",
                "usages": [
                    "signing",
                    "key encipherment",
                    "client auth"
                ]
            },
            "kubelet": {
                "expiry": "43800h",
                "usages": [
                    "signing",
                    "key encipherment",
                    "client auth"
                ]
            },
            "kube-proxy": {
                "expiry": "43800h",
                "usages": [
                    "signing",
                    "key encipherment",
                    "client auth"
                ]
            },
            "admin": {
                "expiry": "43800h",
                "usages": [
                    "signing",
                    "key encipherment",
                    "client auth"
                ]
            }
        }
    }
}
```

##### 创建Kubernetes Master组件证书
创建Kubernetes Api-Server 组件证书
```
cat > ./kubernetes-ca/kubernetes-api-server-ca.json <<EOF
{
  "CN": "kubernetes-api-server-ca",
  "hosts": [
    "127.0.0.1",
    "10.138.232.140",
    "10.138.48.164",
    "10.138.232.252",
    "10.138.24.24",
    "10.254.0.1",
    "kubernetes",
    "kubernetes.default",
    "kubernetes.default.svc",
    "kubernetes.default.svc.cluster",
    "kubernetes.default.svc.cluster.local"
  ],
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
    -ca=./root-ca/kubernetes-root-ca.pem \
    -ca-key=./root-ca/kubernetes-root-ca-key.pem \
    -config=./kubernetes-ca-config.json \
    -profile=api-server ./kubernetes-ca/kubernetes-api-server-ca.json \
    | cfssljson -bare ./kubernetes-ca/kubernetes-api-server-ca
```
注意：
  配置hosts字段中指定授权使用该证书的IP和域名列表，因为现在要生成的证书需要被Kubernetes Master集群各个节点使用，所以这里指定了各个节点的IP和hostname。 另外，我们为了实现kube-apiserver的高可用，我们将在其前面部署一个高可用的负载均衡器，其他组件，通过这个负载均衡器和apiserver进行通信，因此这里在证书请求配置的hosts字段中还要加上这个负载均衡器的IP地址(10.138.232.140)。 同时还要指定集群内部kube-apiserver的多个域名和IP地址10.254.0.1(后边kube-apiserver-service-cluster-ip-range=10.254.0.0/16参数的指定网段的第一个IP)。

创建Kubernetes controller-manager客户端访问Api-Server所需的证书和私钥。 controller-manager证书的签名请求配置kubernetes-controller-manager-ca.json：
```
cat > ./kubernetes-ca/kubernetes-controller-manager-ca.json <<EOF
{
  "CN": "system:kube-controller-manager",
  "hosts": [
    "10.138.232.140",
    "10.138.48.164",
    "10.138.232.252"
  ],
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "CN",
      "ST": "BeiJing",
      "L": "BeiJing",
      "O": "system:kube-controller-manager",
      "OU": "System"
    }
  ]
}
EOF

cfssl gencert \
    -ca=./root-ca/kubernetes-root-ca.pem \
    -ca-key=./root-ca/kubernetes-root-ca-key.pem \
    -config=./kubernetes-ca-config.json \
    -profile=controller-manager ./kubernetes-ca/kubernetes-controller-manager-ca.json \
    | cfssljson -bare ./kubernetes-ca/kubernetes-controller-manager-ca
```

api-server将提取CN作为客户端的用户名，这里是system:kube-controller-manager。Kubernetes api-server预定义的 RBAC使用的ClusterRoleBindings system:kube-controller-manager将用户system:kube-controller-manager与ClusterRole system:kube-controller-manager绑定。



创建Kubernetes scheduler客户端访问Api-Server所需的证书和私钥。 scheduler证书的签名请求配置kubernetes-scheduler-ca.json：
```
cat > ./kubernetes-ca/kubernetes-scheduler-ca.json <<EOF
{
  "CN": "system:kube-scheduler",
  "hosts": [
    "10.138.232.140",
    "10.138.48.164",
    "10.138.232.252"
  ],
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "CN",
      "ST": "BeiJing",
      "L": "BeiJing",
      "O": "system:kube-scheduler",
      "OU": "System"
    }
  ]
}
EOF

cfssl gencert \
    -ca=./root-ca/kubernetes-root-ca.pem \
    -ca-key=./root-ca/kubernetes-root-ca-key.pem \
    -config=./kubernetes-ca-config.json \
    -profile=scheduler ./kubernetes-ca/kubernetes-scheduler-ca.json \
    | cfssljson -bare ./kubernetes-ca/kubernetes-scheduler-ca
```

api-server将提取CN作为客户端的用户名，这里是system:kube-scheduler。Kubernetes api-server预定义的 RBAC使用的ClusterRoleBindings system:kube-scheduler将用户system:kube-scheduler与ClusterRole system:kube-scheduler绑定。
##### 创建Kubernetes Node组件证书

创建Kubernetes kubelet 客户端访问Api-Server所需的证书和私钥。 kubelet 证书的签名请求配置 kubernetes-kubelet-ca.json：
```
cat > ./kubernetes-ca/kubernetes-kubelet-node00-ca.json <<EOF
{
  "CN": "system:node:node00",
  "hosts": [],
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "CN",
      "ST": "BeiJing",
      "L": "BeiJing",
      "O": "system:nodes",
      "OU": "System"
    }
  ]
}
EOF

cfssl gencert \
    -ca=./root-ca/kubernetes-root-ca.pem \
    -ca-key=./root-ca/kubernetes-root-ca-key.pem \
    -config=./kubernetes-ca-config.json \
    -profile=kubelet ./kubernetes-ca/kubernetes-kubelet-node00-ca.json \
    | cfssljson -bare ./kubernetes-ca/kubernetes-kubelet-node00-ca
```

```
cat > ./kubernetes-ca/kubernetes-kubelet-node01-ca.json <<EOF
{
  "CN": "system:node:node01",
  "hosts": [],
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "CN",
      "ST": "BeiJing",
      "L": "BeiJing",
      "O": "system:nodes",
      "OU": "System"
    }
  ]
}
EOF

cfssl gencert \
    -ca=./root-ca/kubernetes-root-ca.pem \
    -ca-key=./root-ca/kubernetes-root-ca-key.pem \
    -config=./kubernetes-ca-config.json \
    -profile=kubelet ./kubernetes-ca/kubernetes-kubelet-node01-ca.json \
    | cfssljson -bare ./kubernetes-ca/kubernetes-kubelet-node01-ca
```


```
cat > ./kubernetes-ca/kubernetes-kubelet-node02-ca.json <<EOF
{
  "CN": "system:node:node02",
  "hosts": [],
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "CN",
      "ST": "BeiJing",
      "L": "BeiJing",
      "O": "system:nodes",
      "OU": "System"
    }
  ]
}
EOF

cfssl gencert \
    -ca=./root-ca/kubernetes-root-ca.pem \
    -ca-key=./root-ca/kubernetes-root-ca-key.pem \
    -config=./kubernetes-ca-config.json \
    -profile=kubelet ./kubernetes-ca/kubernetes-kubelet-node02-ca.json \
    | cfssljson -bare ./kubernetes-ca/kubernetes-kubelet-node02-ca
```
上面我们创建了三个 Node 节点的 kubelet 证书，请注意CN为用户名，使用system:node:<node-name>，每个 Node节点的名字通常是 hostname， 建议与 hostname保持一致(需要验证)
O为用户组，Kubernetes RBAC定义了ClusterRoleBinding将Group system:nodes和ClusterRole system:node关联。


创建Kubernetes kube-proxy 客户端访问Api-Server所需的证书和私钥。 kube-proxy 证书的签名请求配置 kubernetes-kube-proxy-ca.json：
```
cat > ./kubernetes-ca/kubernetes-kube-proxy-ca.json <<EOF
{
  "CN": "system:kube-proxy",
  "hosts": [],
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "CN",
      "ST": "BeiJing",
      "L": "BeiJing",
      "O": "system:kube-proxy",
      "OU": "System"
    }
  ]
}
EOF

cfssl gencert \
    -ca=./root-ca/kubernetes-root-ca.pem \
    -ca-key=./root-ca/kubernetes-root-ca-key.pem \
    -config=./kubernetes-ca-config.json \
    -profile=kube-proxy ./kubernetes-ca/kubernetes-kube-proxy-ca.json \
    | cfssljson -bare ./kubernetes-ca/kubernetes-kube-proxy-ca
```
CN 指定该证书的 User为 system:kube-proxy。Kubernetes RBAC定义了ClusterRoleBinding将system:kube-proxy用户与system:node-proxier 角色绑定。system:node-proxier具有kube-proxy组件访问ApiServer的相关权限。

##### 创建Kubernetes Admin管理证书

创建Kubernetes kube-proxy 客户端访问Api-Server所需的证书和私钥。 kube-proxy 证书的签名请求配置 kubernetes-kube-proxy-ca.json：
```
cat > ./kubernetes-ca/kubernetes-admin-ca.json <<EOF
{
  "CN": "kubernetes-admin",
  "hosts": [
  "10.138.232.140",
  "10.138.48.164",
  "10.138.232.252",
  "10.138.24.24"
  "...其他需要管理访问api-server的admin地址或者域名"
  ],
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [
    {
      "C": "CN",
      "ST": "BeiJing",
      "L": "BeiJing",
      "O": "system:masters",
      "OU": "System"
    }
  ]
}
EOF

cfssl gencert \
    -ca=./root-ca/kubernetes-root-ca.pem \
    -ca-key=./root-ca/kubernetes-root-ca-key.pem \
    -config=./kubernetes-ca-config.json \
    -profile=kube-proxy ./kubernetes-ca/kubernetes-kube-proxy-ca.json \
    | cfssljson -bare ./kubernetes-ca/kubernetes-kube-proxy-ca
```
api-server将提取CN作为客户端的用户名，这里是kubernetes-admin，将提取O作为用户所属的组，这里是system:master。 kube-apiserver预定义了一些 RBAC使用的ClusterRoleBindings，例如 cluster-admin将组system:masters与 ClusterRole cluster-admin绑定，而cluster-admin拥有访问api-server的所有权限，因此kubernetes-admin这个用户将作为集群的超级管理员。(需要进一步验证 RBAC 和 CA证书中 CN O 的关系)

## 配置ETCD 集群
规划ETCD 数据目录(etcd集群token 用于区分在同一台host上安装多套etcd 集群的情况,配合--name 配置)，ETCD集群数据持久化保存，目录混乱会不能正常启动。
/var/lib/etcd/[etcd集群token]/[etcd member name]

使用下面的配置启动ETCD。注意：请根据自己的IP和配置的ETCD name 来进行修改
```

cat > ./etcd-config/etcd-config-node00.yml <<EOF

# This is the configuration file for the etcd server.

# Human-readable name for this member.
name: 'etcd-00'

# Path to the data directory.
data-dir: '/var/lib/etcd/dec0ac166ff2dbf8eab068ca47decaa4/etcd-00'

# Path to the dedicated wal directory.
wal-dir: '/var/lib/etcd/dec0ac166ff2dbf8eab068ca47decaa4/etcd-00/wal-dir'

# Number of committed transactions to trigger a snapshot to disk.
snapshot-count: 10000

# Time (in milliseconds) of a heartbeat interval.
heartbeat-interval: 100

# Time (in milliseconds) for an election to timeout.
election-timeout: 1000

# Raise alarms when backend size exceeds the given quota. 0 means use the
# default quota.
quota-backend-bytes: 0

# 提供本ETCD节点和其他Peer member之间通信的IP和端口多个可以用逗号分开。
listen-peer-urls: https://10.138.48.164:2380

# 提供本ETCD节点监听客户端请求的URL列表，多个可以用逗号分开。
listen-client-urls: https://10.138.48.164:2379

# Maximum number of snapshot files to retain (0 is unlimited).
max-snapshots: 5

# Maximum number of wal files to retain (0 is unlimited).
max-wals: 5

# Comma-separated white list of origins for CORS (cross-origin resource sharing).
cors:

# List of this member's peer URLs to advertise to the rest of the cluster.
# The URLs needed to be a comma-separated list.
#此ETCD member 所在集群的peer网址列表，以向集群的其余节点进行通告。多个URL以逗号分隔。
initial-advertise-peer-urls: https://10.138.48.164:2380,https://10.138.232.252:2380,https://10.138.24.24:2380

＃广播给其他ETCD member、proxy成员的客户端URL的列表，多个URL以逗号分隔。请不要设置为localhost。
advertise-client-urls: https://10.138.48.164:2379

# Discovery URL used to bootstrap the cluster.
discovery:

# Valid values include 'exit', 'proxy'
discovery-fallback: 'proxy'

# HTTP proxy to use for traffic to discovery service.
discovery-proxy:

# DNS domain used to bootstrap initial cluster.
discovery-srv:

# Initial cluster configuration for bootstrapping.
#初始集群节点 member name & peer url 的对应关系描述
initial-cluster: 'etcd-00=https://10.138.48.164:2380,etcd-01=https://10.138.232.252:2380,etcd-02=https://10.138.24.24:2380'

# Initial cluster token for the etcd cluster during bootstrap.
#引导etcd集群的初始集群令牌，防止网络环境中其他ETCD集群之间引导配置混乱。
initial-cluster-token: 'etcd-cluster-dec0ac166ff2dbf8eab068ca47decaa4'

# Initial cluster state ('new' or 'existing').
#初始群集状态('new' or 'existing')
initial-cluster-state: 'new'

# Reject reconfiguration requests that would cause quorum loss.
strict-reconfig-check: false

# Accept etcd V2 client requests
enable-v2: true

# Enable runtime profiling data via HTTP server
enable-pprof: true

# Valid values include 'on', 'readonly', 'off'
proxy: 'off'

# Time (in milliseconds) an endpoint will be held in a failed state.
proxy-failure-wait: 5000

# Time (in milliseconds) of the endpoints refresh interval.
proxy-refresh-interval: 30000

# Time (in milliseconds) for a dial to timeout.
proxy-dial-timeout: 1000

# Time (in milliseconds) for a write to timeout.
proxy-write-timeout: 5000

# Time (in milliseconds) for a read to timeout.
proxy-read-timeout: 0

client-transport-security:


  # Path to the client server TLS cert file.
  配置TLS的客户端验证服务器的证书
  cert-file:

  # Path to the client server TLS key file.
  配置TLS的客户端验证服务器的证书Key
  key-file:

  # Enable client cert authentication.
  打开客户端证书验证,客户端证书必须是trusted-ca-file签署的相关可信证书
  client-cert-auth: true

  # Path to the client server TLS trusted CA key file.
  验证客户端证书的CA可信证书
  trusted-ca-file:

  # Client TLS using generated certificates
  auto-tls: false

peer-transport-security:


  # Path to the peer server TLS cert file.
  cert-file:

  # Path to the peer server TLS key file.
  key-file:

  # Enable peer client cert authentication.
  client-cert-auth: false

  # Path to the peer server TLS trusted CA key file.
  trusted-ca-file:

  # Peer TLS using generated certificates.
  auto-tls: false

# Enable debug-level logging for etcd.
debug: false

# Specify a particular log level for each etcd package (eg: 'etcdmain=CRITICAL,etcdserver=DEBUG'.
log-package-levels:

# Force to create a new one member cluster.
force-new-cluster: false
EOF

etcd --config-file ./etcd-config/etcd-config-node00.yml
```

>(补充验证ETCD gRPC proxy 环节)

>(如果需要使用flannel 补充 ETCD普通Proxy 环节，因为flannel 还不支持ETCD v3)

>(补充验证ETCD 集群细节)

## 配置Kubernetes Master HA

> 部署的Master节点集群由Node00, Node01, Node02 三个节点组成，每个节点上部署kube-apiserver,kube-controller-manager,kube-scheduler三个核心组件。 kube-apiserver的3个实例同时提供服务，在其前端部署一个高可用的负载均衡器作为kube-apiserver的地址。 kube-controller-manager和kube-scheduler也是各自3个实例，在同一时刻只能有1个实例工作，这个实例通过选举产生。

```
(下面这些在二进制准备和证书准备时 全部弄好)
将前面生成的 ca.pem, apiserver-key.pem, apiserver.pem, admin.pem, admin-key.pem, controller-manager.pem, controller-manager-key.pem, scheduler-key.pem, scheduler.pem拷贝到各个节点的/etc/kubernetes/pki目录下：

mkdir -p /etc/kubernetes/pki
cp {ca.pem,apiserver-key.pem,apiserver.pem,admin.pem, admin-key.pem, controller-manager.pem, controller-manager-key.pem,scheduler-key.pem, scheduler.pem} /etc/kubernetes/pki

将Kubernetes二进制包解压后kubernetes/server/bin中的kube-apiserver,kube-controller-manager,kube-scheduler,kubectl,kube-proxy,kubelet拷贝到各节点的/usr/local/bin目录中：

cp {kube-apiserver,kube-controller-manager,kube-scheduler,kubectl,kube-proxy,kubelet} /usr/local/bin/
```

kube-apiserver 启动命令：
```
#cat > ./start-kube-apiserver.sh <<EOF

./bin/kubernetes/server/kube-apiserver \
--apiserver-count=3 \
--advertise-address=${INTERNAL_IP} \
--etcd-servers=${ETCD_ENDPOINTS} \
--etcd-cafile=/opt/ca/root-ca/root-ca.pem \
--etcd-certfile=/opt/ca/etcd-ca/etcd-client.pem \
--etcd-keyfile=/opt/ca/etcd-ca/etcd-client-key.pem \
--storage-backend=etcd3 \
--experimental-bootstrap-token-auth=true \
--token-auth-file=/opt/ca/bin/kubernetes/${kube_bootstrap_tokens_filename} \
--authorization-mode=RBAC \
--kubelet-https=true \
--service-cluster-ip-range=${SERVICE_CIDR} \
--service-node-port-range=${NODE_PORT_RANGE} \
--tls-cert-file=./kubernetes-ca/kubernetes-api-server.pem \
--tls-private-key-file=./kubernetes-ca/kubernetes-api-server-key.pem \
--client-ca-file=./root-ca/root-ca.pem \
--service-account-key-file=./root-ca/root-ca-key.pem \
--allow-privileged=true \
--enable-swagger-ui=true \
--admission-control=NamespaceLifecycle,LimitRanger,ServiceAccount,PersistentVolumeLabel,DefaultStorageClass,ResourceQuota,DefaultTolerationSeconds \
--audit-log-maxage=30 \
--audit-log-maxbackup=3 \
--audit-log-maxsize=100 \
--audit-log-path=/var/log/kubernetes/audit.log \
--v=0

#EOF
```

> 补充使用HAProxy 来对kube-apiserver 进行负载均衡的配置

> 为 kube-controller-manager 和 kube-scheduler 准备作为client 与 kube-apiserver 进行通信使用的kube-config


* 配置 kube-controller-manager 访问 kube-apiserver 的配置文件
```
export KUBE_APISERVER_PROXY="https://10.138.232.140:19999"

./bin/kubernetes/client/kubectl config set-cluster kubernetes \
--certificate-authority="/opt/ca/kubernetes-ca/kubernetes-root-ca.pem" \
--client-certificate="/opt/ca/kubernetes-ca/kubernetes-controller-manager.pem" \
--client-key="/opt/ca/kubernetes-ca/kubernetes-controller-manager-key.pem" \
--server="${KUBE_APISERVER_PROXY}" \
--embed-certs=true \
--kubeconfig=controller-manager.conf


# set-cluster
./bin/kubernetes/client/kubectl config set-cluster kubernetes \
--certificate-authority="/opt/ca/kubernetes-ca/kubernetes-root-ca.pem" \
--embed-certs=true \
--server=${KUBE_APISERVER_PROXY} \
--kubeconfig=controller-manager.conf

# set-credentials
./bin/kubernetes/client/kubectl config set-credentials system:kube-controller-manager \
--client-certificate="/opt/ca/kubernetes-ca/kubernetes-controller-manager.pem" \
--client-key="/opt/ca/kubernetes-ca/kubernetes-admin-controller-manager.pem" \
--embed-certs=true \
--kubeconfig=controller-manager.conf

# set-context
./bin/kubernetes/client/kubectl config set-context system:kube-controller-manager@kubernetes \
--cluster=kubernetes \
--user=system:kube-controller-manager \
--kubeconfig=controller-manager.conf


# set default context
./bin/kubernetes/client/kubectl config use-context system:kube-controller-manager@kubernetes --kubeconfig=controller-manager.conf

```

* kube-controller-manager 的启动配置
```
kube-controller-manager \
--logtostderr=true \
--v=0 \
--master=${KUBE_APISERVER} \
--kubeconfig=/etc/kubernetes/controller-manager.conf \
--cluster-name=kubernetes \
--cluster-signing-cert-file=/etc/kubernetes/pki/ca.pem \
--cluster-signing-key-file=/etc/kubernetes/pki/ca-key.pem \
--service-account-private-key-file=/etc/kubernetes/pki/ca-key.pem \
--root-ca-file=/etc/kubernetes/pki/ca.pem \
--insecure-experimental-approve-all-kubelet-csrs-for-group=system:bootstrappers \
--use-service-account-credentials=true \
--service-cluster-ip-range=10.96.0.0/12 \
--cluster-cidr=10.244.0.0/16 \
--allocate-node-cidrs=true \
--leader-elect=true \
--controllers=*,bootstrapsigner,tokencleaner
```

* 配置 kube-scheduler 访问 kube-apiserver 的配置文件
```
export KUBE_APISERVER_PROXY="https://10.138.232.140:19999"

./bin/kubernetes/client/kubectl config set-cluster kubernetes \
--certificate-authority="/opt/ca/kubernetes-ca/kubernetes-root-ca.pem" \
--client-certificate="/opt/ca/kubernetes-ca/kubernetes-scheduler-ca.pem" \
--client-key="/opt/ca/kubernetes-ca/kubernetes-scheduler-ca.pem" \
--server="${KUBE_APISERVER_PROXY}" \
--embed-certs=true \
--kubeconfig=scheduler.conf


# set-cluster
./bin/kubernetes/client/kubectl config set-cluster kubernetes \
--certificate-authority="/opt/ca/kubernetes-ca/kubernetes-root-ca.pem" \
--embed-certs=true \
--server=${KUBE_APISERVER_PROXY} \
--kubeconfig=scheduler.conf

# set-credentials
./bin/kubernetes/client/kubectl config set-credentials system:kube-scheduler \
--client-certificate="/opt/ca/kubernetes-ca/kubernetes-scheduler.pem" \
--client-key="/opt/ca/kubernetes-ca/kubernetes-scheduler-key.pem" \
--embed-certs=true \
--kubeconfig=scheduler.conf

# set-context
./bin/kubernetes/client/kubectl config set-context system:kube-scheduler@kubernetes \
--cluster=kubernetes \
--user=system:kube-scheduler \
--kubeconfig=scheduler.conf


# set default context
./bin/kubernetes/client/kubectl \
config use-context system:kube-scheduler@kubernetes \
--kubeconfig=controller-manager.conf

```

* kube-scheduler 的启动配置

```
./bin/kubernetes/server/kube-scheduler \
--logtostderr=true \
--v=0 \
--master=${kube_api_server_proxy} \
--kubeconfig=/opt/ca/bin/kubernetes/scheduler.conf \
--leader-elect=true
```

## 配置 Kubernetes Node 节点
