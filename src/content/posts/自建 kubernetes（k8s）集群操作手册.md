---
title: 自建 kubernetes（k8s）集群操作手册
createdAt: 2025-12-08
category: deployment
tags: [kubernetes, cluster]
summary: 自建 kubernetes（k8s）集群操作手册
---

> 备注：若无指定“在 01 节点执行”的命令，则代表需要所有主机执行

## 资源准备

1. 基础设施：服务器（裸金属、ECS 或虚拟机均可），数量 9 台。

   序号 01-03 作为控制平面，配置 2 核心 2Gi 内存

   序号 04-09 作为工作节点，配置 4 核心 8Gi 内存
2. 网络设施：需要可以访问国际互联网，如果没有国际互联网则需要手动导入镜像。
3. 操作系统：Linux（Ubuntu 24.04 LTS）
4. 负载均衡器或 VIP



## 环境准备

操作环境：需要可以直接连接基础设施（SSH、VNC、TELNET或串口均可）



## 操作步骤

### 服务器规划

四台服务器，IP地址如下

| 序号 | 主机名                  | IP地址      | 网段           | VLAN ID |
| ---- | ----------------------- | ----------- | -------------- | ------- |
| 01   | k8s-control-plane-AZ-01 | 10.134.70.1 | 10.134.70.0/24 | 70      |
| 02   | k8s-control-plane-BZ-01 | 10.134.71.1 | 10.134.71.0/24 | 71      |
| 03   | k8s-control-plane-CZ-01 | 10.134.72.1 | 10.134.72.0/24 | 72      |
| 04   | k8s-worker-node-AZ-01   | 10.134.80.1 | 10.134.80.0/24 | 80      |
| 05   | k8s-worker-node-AZ-02   | 10.134.80.2 | 10.134.80.0/24 | 80      |
| 06   | k8s-worker-node-BZ-01   | 10.134.81.1 | 10.134.81.0/24 | 81      |
| 07   | k8s-worker-node-BZ-02   | 10.134.81.2 | 10.134.81.0/24 | 81      |
| 08   | k8s-worker-node-CZ-01   | 10.134.82.1 | 10.134.82.0/24 | 82      |
| 09   | k8s-worker-node-CZ-02   | 10.134.82.2 | 10.134.82.0/24 | 82      |

```mermaid
flowchart LR
    %% ----- 样式定义 -----
    classDef az fill:#F7F9FB,stroke:#A3B1C6,stroke-width:2px,rounded:12px,color:#000
    classDef cp fill:#FFEFD9,stroke:#FF8C00,stroke-width:1.8px,rounded:10px
    classDef worker fill:#E7FBEA,stroke:#3CB043,stroke-width:1.8px,rounded:10px
    classDef vip fill:#E8F3FF,stroke:#5B8FF9,stroke-width:2px,rounded:10px
    classDef dotted stroke-dasharray: 6 6

    %% ----- 顶部 VIP / LB -----
    VIP["🛡 API Server VIP / LoadBalancer"]:::vip

    %% ----- 可用区 AZ -----
    subgraph AZ["可用区 AZ"]
        direction TB

        AZ_CP["☸ Control Plane<br/>k8s-control-plane-AZ-01<br/>10.134.70.1 / VLAN 70"]:::cp

        subgraph AZW["Worker 节点"]
            direction TB
            AZ_W1["🖥 k8s-worker-node-AZ-01<br/>10.134.80.1 / VLAN 80"]:::worker
            AZ_W2["🖥 k8s-worker-node-AZ-02<br/>10.134.80.2 / VLAN 80"]:::worker
        end
    end
    class AZ az


    %% ----- 可用区 BZ -----
    subgraph BZ["可用区 BZ"]
        direction TB

        BZ_CP["☸ Control Plane<br/>k8s-control-plane-BZ-01<br/>10.134.71.1 / VLAN 71"]:::cp

        subgraph BZW["Worker 节点"]
            direction TB
            BZ_W1["🖥 k8s-worker-node-BZ-01<br/>10.134.81.1 / VLAN 81"]:::worker
            BZ_W2["🖥 k8s-worker-node-BZ-02<br/>10.134.81.2 / VLAN 81"]:::worker
        end
    end
    class BZ az


    %% ----- 可用区 CZ -----
    subgraph CZ["可用区 CZ"]
        direction TB

        CZ_CP["☸ Control Plane<br/>k8s-control-plane-CZ-01<br/>10.134.72.1 / VLAN 72"]:::cp

        subgraph CZW["Worker 节点"]
            direction TB
            CZ_W1["🖥 k8s-worker-node-CZ-01<br/>10.134.82.1 / VLAN 82"]:::worker
            CZ_W2["🖥 k8s-worker-node-CZ-02<br/>10.134.82.2 / VLAN 82"]:::worker
        end
    end
    class CZ az


    %% ----- VIP -> 控制平面 -----
    VIP --> AZ_CP
    VIP --> BZ_CP
    VIP --> CZ_CP

    %% ----- 控制平面互联（虚线表示 Etcd 通讯）-----
    AZ_CP ---|Etcd/Control Plane Sync| BZ_CP:::dotted
    BZ_CP ---|Etcd/Control Plane Sync| CZ_CP:::dotted

    %% ----- CP -> Worker -----
    AZ_CP --> AZ_W1
    AZ_CP --> AZ_W2

    BZ_CP --> BZ_W1
    BZ_CP --> BZ_W2

    CZ_CP --> CZ_W1
    CZ_CP --> CZ_W2

```

### 操作系统准备

#### 免密互通

##### 在 9 台服务器中，分别生成 SSH 的公私钥并分发，操作略。

```plain text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIFrLxN90od5HChRJbZpyVKGjMCIMUmk6YT8UA85UiLYO yunyize@Yunyize-RedmiG2022

ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIG8ffgR0FlwppwTT9cbZYph+3aQVaCel6LyhwMq0hIxA ubuntu@k8s-control-plane-AZ-01
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAINtmZ5cBqJH6MH6E9cEO7pbL8mQZw3lK+7YtM+X0MRoM ubuntu@k8s-control-plane-BZ-01
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAICYRU55WRSFAqlsZsEjI9MxT2FG4tlRbBaf6EVL7X84V ubuntu@k8s-control-plane-CZ-01

ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIKOl/AfuLkhUdOAeBKdkG5xBl5lYNUG+kqpsUXgaQZHI ubuntu@k8s-worker-node-AZ-01
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIHsVRmXZj/QT40R2LEwCRwtxmFxV/3Mc032S18SBVYAp ubuntu@k8s-worker-node-AZ-02

ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIDv6lt554I8SiEinpKhyF37v61zEt1o0XA2GNfksby5C ubuntu@k8s-worker-node-BZ-01
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIP2p+Tj3L1l6/PhoVbKq+nRcNI4xxEpfBK1hK1orB+3y ubuntu@k8s-worker-node-BZ-02

ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIFqvNpCcoM5tWiGhXz3Aq7aE5biK6GuHKo5w/Av6X1eI ubuntu@k8s-worker-node-CZ-01
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAINIIdR9yau1AgydUCqK28dy0bdGhxmbcd7iEKlmr/Wxj ubuntu@k8s-worker-node-CZ-02
```

![image-20251208181611630](C:\Users\Yunyize\SynologyDrive\TyporaImages\image-20251208181611630.png)



#### 配置 hosts 映射

##### 查看 `/etc/hosts` 文件内容

```plain text
ubuntu@k8s-control-plane-AZ-01:~$ cat /etc/hosts
127.0.0.1 localhost
::1 localhost ip6-localhost ip6-loopback

10.134.70.1 k8s-control-plane-AZ-01
10.134.71.1 k8s-control-plane-BZ-01
10.134.72.1 k8s-control-plane-CZ-01

10.134.80.1 k8s-worker-node-AZ-01
10.134.80.2 k8s-worker-node-AZ-02
10.134.81.1 k8s-worker-node-BZ-01
10.134.81.2 k8s-worker-node-BZ-02
10.134.82.1 k8s-worker-node-CZ-01
10.134.82.2 k8s-worker-node-CZ-02
ubuntu@k8s-control-plane-AZ-01:~$
```

##### 使用如下命令分发到各各机器

```bash
# 在 01 节点执行

# 分发
scp /etc/hosts ubuntu@k8s-control-plane-AZ-01:/tmp/hosts
scp /etc/hosts ubuntu@k8s-control-plane-BZ-01:/tmp/hosts
scp /etc/hosts ubuntu@k8s-control-plane-CZ-01:/tmp/hosts
scp /etc/hosts ubuntu@k8s-worker-node-AZ-01:/tmp/hosts
scp /etc/hosts ubuntu@k8s-worker-node-AZ-02:/tmp/hosts
scp /etc/hosts ubuntu@k8s-worker-node-BZ-01:/tmp/hosts
scp /etc/hosts ubuntu@k8s-worker-node-BZ-02:/tmp/hosts
scp /etc/hosts ubuntu@k8s-worker-node-CZ-01:/tmp/hosts
scp /etc/hosts ubuntu@k8s-worker-node-CZ-02:/tmp/hosts
```

##### 使用如下命令覆盖原主机的 `/etc/hosts` 文件

```bash
sudo mv -f /tmp/hosts /etc/hosts
```

##### 随机抽查一个工作节点

![image-20251208182611560](C:\Users\Yunyize\SynologyDrive\TyporaImages\image-20251208182611560.png)



#### 配置软件镜像源仓库（南京大学）

如下

```plain text
ubuntu@k8s-control-plane-AZ-01:~$ cat /etc/apt/sources.list.d/ubuntu.sources 
Types: deb
URIs: https://mirror.nju.edu.cn/ubuntu
Suites: noble noble-updates noble-backports
Components: main restricted universe multiverse
Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg

Types: deb
URIs: https://mirror.nju.edu.cn/ubuntu
Suites: noble-security
Components: main restricted universe multiverse
Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg

ubuntu@k8s-control-plane-AZ-01:~$
```

分发到各各机器

```bash
# 在 01 节点执行

scp /etc/apt/sources.list.d/ubuntu.sources ubuntu@k8s-control-plane-AZ-01:/tmp/ubuntu.sources
scp /etc/apt/sources.list.d/ubuntu.sources ubuntu@k8s-control-plane-BZ-01:/tmp/ubuntu.sources
scp /etc/apt/sources.list.d/ubuntu.sources ubuntu@k8s-control-plane-CZ-01:/tmp/ubuntu.sources
scp /etc/apt/sources.list.d/ubuntu.sources   ubuntu@k8s-worker-node-AZ-01:/tmp/ubuntu.sources
scp /etc/apt/sources.list.d/ubuntu.sources   ubuntu@k8s-worker-node-AZ-02:/tmp/ubuntu.sources
scp /etc/apt/sources.list.d/ubuntu.sources   ubuntu@k8s-worker-node-BZ-01:/tmp/ubuntu.sources
scp /etc/apt/sources.list.d/ubuntu.sources   ubuntu@k8s-worker-node-BZ-02:/tmp/ubuntu.sources
scp /etc/apt/sources.list.d/ubuntu.sources   ubuntu@k8s-worker-node-CZ-01:/tmp/ubuntu.sources
scp /etc/apt/sources.list.d/ubuntu.sources   ubuntu@k8s-worker-node-CZ-02:/tmp/ubuntu.sources
```

覆盖

```bash
sudo mv -f /tmp/ubuntu.sources /etc/apt/sources.list.d/ubuntu.sources
```



#### 配置代理

> 备注：无国际互联网条件可以不做本操作

##### 配置系统代理

```bash
# 配置 http 代理
echo "export HTTP_PROXY=http://10.134.1.3:7890" | sudo tee -a /etc/profile

# 配置 https 代理
echo "export HTTPS_PROXY=http://10.134.1.3:7890" | sudo tee -a /etc/profile

# 设置本地网络不走代理
echo "export NO_PROXY=127.0.0.0/8,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16" | sudo tee -a /etc/profile
```

#### 更新系统

```bash
sudo apt update && sudo apt upgrade -y
```



#### 配置 IPv4 数据包转发

```bash
# 设置所需的 sysctl 参数，参数在重新启动后保持不变
echo "net.ipv4.ip_forward = 1" | sudo tee /etc/sysctl.d/k8s.conf

# 应用 sysctl 参数而不重新启动
sudo sysctl --system
```



#### 安装容器运行时

```bash
sudo apt install containerd -y
```



#### 配置 containerd

```bash
# 生成 containerd 的配置文件夹
sudo mkdir /etc/containerd/
```

##### 创建默认配置文件

```bash
# 在 01 节点执行

# 生成默认配置文件
containerd config default | sudo tee /etc/containerd/config.toml

# 更新重载沙箱（pause）镜像
sudo sed -i "s/pause:3.8/pause:3.10/g" /etc/containerd/config.toml

# 变更 Cgroup 驱动
sudo sed -i "s/SystemdCgroup = false/SystemdCgroup = true/g" /etc/containerd/config.toml

# 分发
scp /etc/containerd/config.toml ubuntu@k8s-control-plane-AZ-01:/tmp/config.toml
scp /etc/containerd/config.toml ubuntu@k8s-control-plane-BZ-01:/tmp/config.toml
scp /etc/containerd/config.toml ubuntu@k8s-control-plane-CZ-01:/tmp/config.toml
scp /etc/containerd/config.toml   ubuntu@k8s-worker-node-AZ-01:/tmp/config.toml
scp /etc/containerd/config.toml   ubuntu@k8s-worker-node-AZ-02:/tmp/config.toml
scp /etc/containerd/config.toml   ubuntu@k8s-worker-node-BZ-01:/tmp/config.toml
scp /etc/containerd/config.toml   ubuntu@k8s-worker-node-BZ-02:/tmp/config.toml
scp /etc/containerd/config.toml   ubuntu@k8s-worker-node-CZ-01:/tmp/config.toml
scp /etc/containerd/config.toml   ubuntu@k8s-worker-node-CZ-02:/tmp/config.toml

# 覆盖
ssh ubuntu@k8s-control-plane-AZ-01 sudo mv -f /tmp/config.toml /etc/containerd/config.toml
ssh ubuntu@k8s-control-plane-BZ-01 sudo mv -f /tmp/config.toml /etc/containerd/config.toml
ssh ubuntu@k8s-control-plane-CZ-01 sudo mv -f /tmp/config.toml /etc/containerd/config.toml
ssh ubuntu@k8s-worker-node-AZ-01   sudo mv -f /tmp/config.toml /etc/containerd/config.toml
ssh ubuntu@k8s-worker-node-AZ-02   sudo mv -f /tmp/config.toml /etc/containerd/config.toml
ssh ubuntu@k8s-worker-node-BZ-01   sudo mv -f /tmp/config.toml /etc/containerd/config.toml
ssh ubuntu@k8s-worker-node-BZ-02   sudo mv -f /tmp/config.toml /etc/containerd/config.toml
ssh ubuntu@k8s-worker-node-CZ-01   sudo mv -f /tmp/config.toml /etc/containerd/config.toml
ssh ubuntu@k8s-worker-node-CZ-02   sudo mv -f /tmp/config.toml /etc/containerd/config.toml
```

##### 重启 containerd


```bash
sudo systemctl restart containerd && sudo systemctl enable containerd
```

> 配置代理，如果没有国际互联网环境可以跳过

#####  配置 containerd 代理

```bash
sudo mkdir -p /etc/systemd/system/containerd.service.d
echo -e "[Service]\nEnvironment=\"HTTP_PROXY=http://10.134.1.3:7890\"\nEnvironment=\"HTTPS_PROXY=http://10.134.1.3:7890\"\nEnvironment=\"NO_PROXY=127.0.0.0/8,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,localhost,.svc,.cluster.local\"" | sudo tee /etc/systemd/system/containerd.service.d/http-proxy.conf

# 刷新 daemon 并重启
sudo systemctl daemon-reload && sudo systemctl restart containerd
```



### kubernetes 安装准备

#### 配置 k8s 软件源

##### 配置 GPG 证书

```bash
# 安装 GPG 等基础软件
sudo apt-get update && sudo apt-get install -y apt-transport-https ca-certificates curl gpg

# 在 01 机器上执行
curl -fsSL https://mirrors.nju.edu.cn/kubernetes/core:/stable:/v1.34/deb/Release.key | sudo gpg --dearmor --yes -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

# 分发
scp /etc/apt/keyrings/kubernetes-apt-keyring.gpg ubuntu@k8s-control-plane-AZ-01:/tmp/kubernetes-apt-keyring.gpg
scp /etc/apt/keyrings/kubernetes-apt-keyring.gpg ubuntu@k8s-control-plane-BZ-01:/tmp/kubernetes-apt-keyring.gpg
scp /etc/apt/keyrings/kubernetes-apt-keyring.gpg ubuntu@k8s-control-plane-CZ-01:/tmp/kubernetes-apt-keyring.gpg
scp /etc/apt/keyrings/kubernetes-apt-keyring.gpg   ubuntu@k8s-worker-node-AZ-01:/tmp/kubernetes-apt-keyring.gpg
scp /etc/apt/keyrings/kubernetes-apt-keyring.gpg   ubuntu@k8s-worker-node-AZ-02:/tmp/kubernetes-apt-keyring.gpg
scp /etc/apt/keyrings/kubernetes-apt-keyring.gpg   ubuntu@k8s-worker-node-BZ-01:/tmp/kubernetes-apt-keyring.gpg
scp /etc/apt/keyrings/kubernetes-apt-keyring.gpg   ubuntu@k8s-worker-node-BZ-02:/tmp/kubernetes-apt-keyring.gpg
scp /etc/apt/keyrings/kubernetes-apt-keyring.gpg   ubuntu@k8s-worker-node-CZ-01:/tmp/kubernetes-apt-keyring.gpg
scp /etc/apt/keyrings/kubernetes-apt-keyring.gpg   ubuntu@k8s-worker-node-CZ-02:/tmp/kubernetes-apt-keyring.gpg

# 覆盖
ssh ubuntu@k8s-control-plane-AZ-01 sudo mv -f /tmp/kubernetes-apt-keyring.gpg /etc/apt/keyrings/kubernetes-apt-keyring.gpg
ssh ubuntu@k8s-control-plane-BZ-01 sudo mv -f /tmp/kubernetes-apt-keyring.gpg /etc/apt/keyrings/kubernetes-apt-keyring.gpg
ssh ubuntu@k8s-control-plane-CZ-01 sudo mv -f /tmp/kubernetes-apt-keyring.gpg /etc/apt/keyrings/kubernetes-apt-keyring.gpg
ssh ubuntu@k8s-worker-node-AZ-01   sudo mv -f /tmp/kubernetes-apt-keyring.gpg /etc/apt/keyrings/kubernetes-apt-keyring.gpg
ssh ubuntu@k8s-worker-node-AZ-02   sudo mv -f /tmp/kubernetes-apt-keyring.gpg /etc/apt/keyrings/kubernetes-apt-keyring.gpg
ssh ubuntu@k8s-worker-node-BZ-01   sudo mv -f /tmp/kubernetes-apt-keyring.gpg /etc/apt/keyrings/kubernetes-apt-keyring.gpg
ssh ubuntu@k8s-worker-node-BZ-02   sudo mv -f /tmp/kubernetes-apt-keyring.gpg /etc/apt/keyrings/kubernetes-apt-keyring.gpg
ssh ubuntu@k8s-worker-node-CZ-01   sudo mv -f /tmp/kubernetes-apt-keyring.gpg /etc/apt/keyrings/kubernetes-apt-keyring.gpg
ssh ubuntu@k8s-worker-node-CZ-02   sudo mv -f /tmp/kubernetes-apt-keyring.gpg /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

##### 配置软件源

```bash
# 在 01 机器上执行
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://mirrors.nju.edu.cn/kubernetes/core:/stable:/v1.34/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

# 分发
scp /etc/apt/sources.list.d/kubernetes.list ubuntu@k8s-control-plane-AZ-01:/tmp/kubernetes.list
scp /etc/apt/sources.list.d/kubernetes.list ubuntu@k8s-control-plane-BZ-01:/tmp/kubernetes.list
scp /etc/apt/sources.list.d/kubernetes.list ubuntu@k8s-control-plane-CZ-01:/tmp/kubernetes.list
scp /etc/apt/sources.list.d/kubernetes.list   ubuntu@k8s-worker-node-AZ-01:/tmp/kubernetes.list
scp /etc/apt/sources.list.d/kubernetes.list   ubuntu@k8s-worker-node-AZ-02:/tmp/kubernetes.list
scp /etc/apt/sources.list.d/kubernetes.list   ubuntu@k8s-worker-node-BZ-01:/tmp/kubernetes.list
scp /etc/apt/sources.list.d/kubernetes.list   ubuntu@k8s-worker-node-BZ-02:/tmp/kubernetes.list
scp /etc/apt/sources.list.d/kubernetes.list   ubuntu@k8s-worker-node-CZ-01:/tmp/kubernetes.list
scp /etc/apt/sources.list.d/kubernetes.list   ubuntu@k8s-worker-node-CZ-02:/tmp/kubernetes.list

# 覆盖
ssh ubuntu@k8s-control-plane-AZ-01 sudo mv -f /tmp/kubernetes.list /etc/apt/sources.list.d/kubernetes.list
ssh ubuntu@k8s-control-plane-BZ-01 sudo mv -f /tmp/kubernetes.list /etc/apt/sources.list.d/kubernetes.list
ssh ubuntu@k8s-control-plane-CZ-01 sudo mv -f /tmp/kubernetes.list /etc/apt/sources.list.d/kubernetes.list
ssh ubuntu@k8s-worker-node-AZ-01   sudo mv -f /tmp/kubernetes.list /etc/apt/sources.list.d/kubernetes.list
ssh ubuntu@k8s-worker-node-AZ-02   sudo mv -f /tmp/kubernetes.list /etc/apt/sources.list.d/kubernetes.list
ssh ubuntu@k8s-worker-node-BZ-01   sudo mv -f /tmp/kubernetes.list /etc/apt/sources.list.d/kubernetes.list
ssh ubuntu@k8s-worker-node-BZ-02   sudo mv -f /tmp/kubernetes.list /etc/apt/sources.list.d/kubernetes.list
ssh ubuntu@k8s-worker-node-CZ-01   sudo mv -f /tmp/kubernetes.list /etc/apt/sources.list.d/kubernetes.list
ssh ubuntu@k8s-worker-node-CZ-02   sudo mv -f /tmp/kubernetes.list /etc/apt/sources.list.d/kubernetes.list
```

### 安装 kubernetes

#### 安装 kubelet kubeadm 和 kubectl

```bash
sudo apt update && sudo apt-get install -y kubelet kubeadm kubectl
```

##### 锁定版本

```bash
sudo apt-mark hold kubelet kubeadm kubectl
```

##### 启用 kubelet

> 可选：先启用 kubelet 服务，再运行 kubeadm。如果执行本操作，kubelet 现在每隔几秒就会重启，因为它陷入了一个等待 kubeadm 指令的死循环。

```bash
sudo systemctl enable --now kubelet
```

#### 初始化 control plane

这里设置 `CIDR` 为 `10.154.0.0/16`，根据需求自行修改即可

```bash
sudo -E kubeadm init \
  --apiserver-advertise-address=10.134.70.1 \
  --pod-network-cidr=10.244.0.0/16 \
  --service-cidr=10.245.0.0/16 \
  --v=6
```

初始化完成如下

![image-20251209115114518](C:\Users\Yunyize\SynologyDrive\TyporaImages\image-20251209115114518.png)

>  记得复制好 token

#### 加载 calico 网络插件

```bash
# 01 节点执行

# 下载 calico 插件配置文件
wget https://docs.projectcalico.org/manifests/calico.yaml

# 修改配置文件的 CALICO_IPV4POOL_CIDR 字段
# 将其改成前面初始化所用到的 pod cidr
#- name: CALICO_IPV4POOL_CIDR
#  value: "10.244.0.0/16"
```

![image-20251211102306252](C:\Users\Yunyize\SynologyDrive\TyporaImages\image-20251211102306252.png)

```bash
# 修改完成后，使用配置文件
kubectl apply -f calico.yaml

# 如果出现 kubectl 无法使用，可能是没有配置文件
# 在你初始化集群的时候会提示让你配置配置文件
# 使用下面的命令初始化 kubectl 的配置文件
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```



#### 工作节点加入集群

使用初始化时候生成的 token 加入集群

```bash
# 在除了 02、03 序号的机器上执行下面的命令，加入节点
# 因为 02、03 序号为预留控制平面高可用
sudo -E kubeadm join 10.134.70.1:6443 --token t6x9wg.vdxytql4skxc0di6 \
  --discovery-token-ca-cert-hash sha256:ca5b3a68d678944575f9d3c3efb4d67b448e5b928ff0e2bfbff01f5ac52b07a3 \
  --v=6
```

查看所有已加入的 `node`

```bash
kubectl get nodes -owide
```

![image-20251211102704304](C:\Users\Yunyize\SynologyDrive\TyporaImages\image-20251211102704304.png)

### 配置控制平面高可用

根据采购的 LB 或者 VIP，配置不同的 controlPlaneEndpoint 地址即可，这边使用 nginx 模拟高可用负载均衡器。

#### 配置 nginx 的 lb

修改 nginx 配置文件，添加 stream 流

```plain text
# --- 新增以下 stream 块 ---
stream {
    upstream kube_apiserver {
        server 10.134.70.1:6443;
    }

    server {
        listen 6443;
        proxy_pass kube_apiserver;
        proxy_timeout 10s;
    }
}
```

#### 修改 01 控制平面的 kubeadm 配置文件

##### 备份配置文件

```bash
kubectl -n kube-system get cm kubeadm-config -o yaml > kubeadm-config-backup.yaml
```

##### 修改控制平面 Endpoint

```bash
kubectl -n kube-system edit cm kubeadm-config
```

添加如下行，端点地址填写你的 LB 地址

![image-20251211112113316](C:\Users\Yunyize\SynologyDrive\TyporaImages\image-20251211112113316.png)

#### 修改控制平面的证书 SANs

同一个文件，加上这些信息

![image-20251211114845372](C:\Users\Yunyize\SynologyDrive\TyporaImages\image-20251211114845372.png)

#### 更新证书

##### 导出配置文件

```bash
kubectl -n kube-system get cm kubeadm-config -o jsonpath='{.data.ClusterConfiguration}' > kubeadm-config.yaml
```

##### 更新证书

```bash
# 删除原证书
sudo rm /etc/kubernetes/pki/apiserver.*

# 生成新的
sudo kubeadm init phase certs apiserver --config=/home/ubuntu/kubeadm-config.yaml

# 重启 kubelet
sudo systemctl restart kubelet
```

![image-20251211115124656](C:\Users\Yunyize\SynologyDrive\TyporaImages\image-20251211115124656.png)

#### BZ、CZ 控制平面加入

##### AZ（01 节点）生成证书的 key

```bash
sudo kubeadm init phase upload-certs --upload-certs
```

![image-20251211115156262](C:\Users\Yunyize\SynologyDrive\TyporaImages\image-20251211115156262.png)

```plain text
ubuntu@k8s-control-plane-AZ-01:~$ sudo kubeadm init phase upload-certs --upload-certs
[upload-certs] Storing the certificates in Secret "kubeadm-certs" in the "kube-system" Namespace
[upload-certs] Using certificate key:
f58c2a47d446696d63d0303e4a6d09fe1b0e71f7a0e4997c70f70e266299ebc4
```



##### AZ（01 节点）生成加入命令

```bash
sudo kubeadm token create --print-join-command
```

![image-20251211112336595](C:\Users\Yunyize\SynologyDrive\TyporaImages\image-20251211112336595.png)

```bash
# 复制原文，修改
# 这是原文
kubeadm join 10.134.70.1:6443 --token c11pt1.e0wvd0saq9zsrtal --discovery-token-ca-cert-hash sha256:30ce2f3f4f123caaa210c4af720cfdb969054e0c366fa960e09d26beade4b115 

# 修改后，修改内容是修改加入的 ip 为 lb 的地址
# 还有指定为控制平面和证书的 key
sudo kubeadm join 10.134.60.1:6443 \
  --token c11pt1.e0wvd0saq9zsrtal \
  --discovery-token-ca-cert-hash sha256:30ce2f3f4f123caaa210c4af720cfdb969054e0c366fa960e09d26beade4b115 \
  --control-plane \
  --certificate-key f58c2a47d446696d63d0303e4a6d09fe1b0e71f7a0e4997c70f70e266299ebc4
```

##### BZ、CZ 加入控制平面

```bash
# 再 02、03 机器上执行上面修改后的配置文件
sudo kubeadm join 10.134.60.1:6443 \
  --token c11pt1.e0wvd0saq9zsrtal \
  --discovery-token-ca-cert-hash sha256:30ce2f3f4f123caaa210c4af720cfdb969054e0c366fa960e09d26beade4b115 \
  --control-plane \
  --certificate-key f58c2a47d446696d63d0303e4a6d09fe1b0e71f7a0e4997c70f70e266299ebc4
```

##### 验证

```bash
kubectl get nodes -owide
```

![image-20251211115802563](C:\Users\Yunyize\SynologyDrive\TyporaImages\image-20251211115802563.png)

#### 给工作节点分配 role

```bash
kubectl label node k8s-worker-node-az-01 node-role.kubernetes.io/worker=""
kubectl label node k8s-worker-node-az-02 node-role.kubernetes.io/worker=""
kubectl label node k8s-worker-node-bz-01 node-role.kubernetes.io/worker=""
kubectl label node k8s-worker-node-bz-02 node-role.kubernetes.io/worker=""
kubectl label node k8s-worker-node-cz-01 node-role.kubernetes.io/worker=""
kubectl label node k8s-worker-node-cz-02 node-role.kubernetes.io/worker=""
```

![image-20251211115922377](C:\Users\Yunyize\SynologyDrive\TyporaImages\image-20251211115922377.png)

#### 修改 kubectl 的端点

我们现在一直操作的是 01 服务器，我们可用在其他的主机上配置 kubectl，原理是一样的，我这里直接修改 01服务器的端点。

```bash
# 原本是直接指向的本机的 kube api，这里改到 lb 的 ip
sed -i "s/10.134.70.1:6443/10.134.60.1:6443/g" .kube/config
```

![image-20251211120538387](C:\Users\Yunyize\SynologyDrive\TyporaImages\image-20251211120538387.png)

没有出现报错，高可用节点至此搭建完毕，全文完。

