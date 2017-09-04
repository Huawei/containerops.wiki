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
