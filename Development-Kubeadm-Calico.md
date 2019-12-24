![Kubeadm Flannel](https://github.com/aaric/spring-boot-2-achieve/raw/master/docs/images/pipeline-kubernetes.png "Kubernetes")

> kubernetes，简称K8s，是用8代替8个字符“ubernete”而成的缩写。Kubernetes的目标是让部署容器化的应用简单并且高效（powerful），Kubernetes提供了应用部署，规划，更新，维护的一种机制。（[使用Flannel网络搭建方式](https://github.com/aaric/spring-boot-2-achieve/wiki/Development-Kubeadm-Flannel "Flannel ")）

## 1. 环境准备

### 1.1 检查k8s集群主机mac地址uuid唯一

```bash
# su - root
# @see https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/
sh > cat /sys/class/dmi/id/product_uuid
```

### 1.2 关闭selinux和firewalld

```bash
# su - root
sh> sed -i --follow-symlinks "s/^SELINUX=enforcing/SELINUX=disabled/g"  /etc/selinux/config
sh> setenforce 0 && getenforce
sh> systemctl stop firewalld && systemctl disable firewalld
```

### 1.3 禁用swap分区

```bash
# su - root
## 1. 忽略Swap
sh> tee /etc/sysconfig/kubelet <<-EOF
KUBELET_EXTRA_ARGS=--fail-swap-on=false
EOF

## 2. 官方推荐，二选一
sh> swapoff -a
sh> sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
```

### 1.4 设置主机名并配置hosts

```bash
# su - root
# hostname
sh> hostnamectl set-hostname k8s-master  # execute by linux7-1
sh> hostnamectl set-hostname k8s-node01  # execute by linux7-2
sh> hostnamectl set-hostname k8s-node02  # execute by linux7-3
sh> cat /etc/hostname  # query

# hosts
sh> tee -a /etc/hosts <<-EOF

# k8s(ipv4) cluster
192.168.56.200 k8s-master
192.168.56.201 k8s-node01
192.168.56.202 k8s-node02
EOF
```

### 1.5 设置时区和时间同步

```bash
# su - root
sh> timedatectl set-timezone Asia/Shanghai

# master
sh> vim /etc/chrony.conf
///vim
server ntp.aliyun.com iburst
server time.windows.com iburst

allow 192.168.0.0/16
///
sh> systemctl enable chronyd && systemctl start chronyd
sh> chronyc sources -v

# slaves
sh> vim /etc/chrony.conf
///vim
server k8s-master iburst
///
sh> systemctl enable chronyd && systemctl start chronyd
sh> chronyc sources -v
```

### 1.6 将桥接的IPv4流量传递到iptables

```bash
# su - root
# release
sh> cat /etc/redhat-release
CentOS Linux release 7.6.1810 (Core)

# ipv6
sh> tee -a /etc/sysctl.conf <<-EOF
net.ipv6.conf.all.disable_ipv6 = 0
net.ipv6.conf.default.disable_ipv6 = 0
net.ipv6.conf.lo.disable_ipv6 = 0
EOF
sh> sysctl --system

# bridge
sh> tee /etc/sysctl.d/k8s.conf <<-EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF
sh> sysctl -p /etc/sysctl.d/k8s.conf

# fixed sysctl error
## sysctl: cannot stat bridge-nf-call-ip6tables: No such file or directory
## sysctl: cannot stat bridge-nf-call-iptables: No such file or directory
sh> tee /etc/sysconfig/modules/br_netfilter.modules <<-EOF
#!/bin/bash
/sbin/modprobe -- br_netfilter
EOF
sh> chmod 755 /etc/sysconfig/modules/br_netfilter.modules
sh> sh /etc/sysconfig/modules/br_netfilter.modules
sh> lsmod | grep br_netfilter
sh> sysctl -p /etc/sysctl.d/k8s.conf
```

### 1.7 开启ipvs

```bash
# su - root
sh> tee /etc/sysconfig/modules/ipvs.modules <<-EOF
#!/bin/bash
modprobe -- ip_vs
modprobe -- ip_vs_rr
modprobe -- ip_vs_wrr
modprobe -- ip_vs_sh
modprobe -- nf_conntrack_ipv4
EOF
sh> chmod 755 /etc/sysconfig/modules/ipvs.modules
sh> bash /etc/sysconfig/modules/ipvs.modules
sh> lsmod | grep -e ip_vs -e ip_vs_rr -e ip_vs_wrr -e ip_vs_sh -e nf_conntrack_ipv4
sh> yum install ipset ipvsadm -y
sh> ipvsadm -Ln
```

## 2. 部署Docker环境

### 2.1 使用yum安装Docker社区版本

```bash
# su - root
sh> yum install yum-utils device-mapper-persistent-data lvm2 -y
sh> yum-config-manager --add-repo http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
sh> yum list docker-ce --showduplicates | sort -r
sh> yum install docker-ce-18.06.3.ce -y
sh> systemctl enable docker --now
```

### 2.2 配置阿里云Docker镜像加速地址

```bash
# su - root
sh> mkdir -p /etc/docker && tee /etc/docker/daemon.json <<-EOF
{
  "registry-mirrors": ["http://hub-mirror.c.163.com"],
  "exec-opts": ["native.cgroupdriver=systemd"],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m"
  },
  "storage-driver": "overlay2",
  "storage-opts": [
    "overlay2.override_kernel_check=true"
  ]
}
EOF
sh> systemctl daemon-reload && systemctl restart docker
```

## 3. 安装kubeadm，kubelet和kubectl

### 3.1 配置k8s阿里云yum源

```bash
# su - root
sh> tee /etc/yum.repos.d/kubernetes.repo <<-EOF
[kubernetes]
name=Kubernetes
baseurl=https://mirrors.aliyun.com/kubernetes/yum/repos/kubernetes-el7-x86_64
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://mirrors.aliyun.com/kubernetes/yum/doc/yum-key.gpg https://mirrors.aliyun.com/kubernetes/yum/doc/rpm-package-key.gpg
EOF
```

### 3.2 安装k8s软件包

```bash
# su - root
# kubeadm： 引导集群的命令
# kubelet：集群中运行任务的代理程序
# kubectl：命令行管理工具
sh> #yum list kubeadm --showduplicates | sort -r
sh> yum install kubeadm-1.16.4 kubelet-1.16.4 kubectl-1.16.4 -y  # 1.16.4
sh> systemctl enable kubelet
```

## 4. 部署Master节点

```bash
# su - root
# master, reinit by 'kubeadm reset'
## init
sh> echo $(ip addr show enp0s8 | grep -Po 'inet \K[\d.]+')
sh> kubeadm config images list
sh> kubeadm init \
  --kubernetes-version=v1.16.4 \
  --image-repository=registry.aliyuncs.com/google_containers \
  --pod-network-cidr=192.168.0.0/16 \
  --apiserver-advertise-address=192.168.56.200 \
  --apiserver-cert-extra-sans=192.168.56.200 \
  --ignore-preflight-errors=Swap

## execute by console tips
sh> mkdir -p $HOME/.kube
sh> sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sh> sudo chown $(id -u):$(id -g) $HOME/.kube/config
## status
sh> kubectl get nodes
sh> kubectl get pods --all-namespaces
## copy to others
sh> ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa
sh> ssh-copy-id root@k8s-node01
sh> ssh-copy-id root@k8s-node02
sh> scp /etc/kubernetes/admin.conf root@k8s-node01:/etc/kubernetes
sh> scp /etc/kubernetes/admin.conf root@k8s-node02:/etc/kubernetes

# slaves
sh> mkdir -p $HOME/.kube
sh> sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sh> sudo chown $(id -u):$(id -g) $HOME/.kube/config

# **reset**
## master, slaves
sh> kubeadm reset
sh> systemctl restart kubelet
sh> ipvsadm --clear
sh> rm -rf $HOME/.kube
```

## 5. 部署Calico网络（CNI）

```bash
# su - root
# master
sh> wget https://docs.projectcalico.org/v3.10/manifests/calico.yaml
sh> docker pull calico/cni:v3.10.2
sh> docker pull calico/node:v3.10.2
sh> docker pull calico/kube-controllers:v3.10.2
sh> docker pull calico/pod2daemon-flexvol:v3.10.2
sh> kubectl apply -f calico.yaml
sh> kubectl get nodes
sh> kubectl get pods --all-namespaces
# slaves
sh> docker pull calico/cni:v3.10.2
sh> docker pull calico/pod2daemon-flexvol:v3.10.2

# ipvs
sh> kubectl edit cm kube-proxy -n kube-system
'''
    mode: "ipvs"
'''
sh> #kubectl patch daemonset kube-proxy -p "{\"spec\":{\"template\":{\"metadata\":{\"annotations\":{\"date\":\"`date +'%s'`\"}}}}}" -n kube-system
sh> kubectl get pods -n kube-system | grep proxy
sh> kubectl get pod -n kube-system | grep kube-proxy | awk '{system("kubectl delete pod "$1" -n kube-system")}'
sh> kubectl logs kube-proxy-gbdz6 -n kube-system
sh> curl 127.0.0.1:10249/proxyMode
sh> sudo ipvsadm -Ln
```

## 6. 部署Node节点

```bash
# su - root
# join
## slaves
## kubeadm join <master-ip>:<master-port> --token <token> --discovery-token-ca-cert-hash sha256:<hash>
sh> kubeadm join 192.168.56.200:6443 --token r6is6h.sr2vg1ck99xnsqxd \
  --discovery-token-ca-cert-hash sha256:0a3393bb0944d4e0d4d14b0b52e01db13ffbe28ca61dde7b5659a56a13c52edc \
  --ignore-preflight-errors=Swap
sh> kubectl get pods --all-namespaces

# status
## master
sh> kubectl get nodes
sh> ipvsadm -Ln

# **token expired**
## master
sh> kubeadm token list
sh> kubeadm token create
sh> kubeadm token list | awk -F " " '{print $1}' | tail -n 1
sh> openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt | openssl rsa -pubin -outform der 2>/dev/null | openssl dgst -sha256 -hex | sed 's/^.* //'

# **delete**
## master
sh> kubectl drain k8s-node0x --delete-local-data --force --ignore-daemonsets
sh> kubectl delete node k8s-node0x
## slaves
sh> rm -f /etc/kubernetes/kubelet.conf
sh> rm -f /etc/kubernetes/pki/ca.crt
sh> netstat -ntpl | grep 10250  # kill -9 ${pid}
```

## 7. 部署Web UI（Dashboard）

### 7.1 创建Dashboard

```bash
# su - root
# master
sh> wget -O kubernetes-dashboard.yaml https://raw.githubusercontent.com/kubernetes/dashboard/v2.0.0-beta8/aio/deploy/recommended.yaml
sh> vim kubernetes-dashboard.yaml
///vim
## 'kind: Service'
spec:
  type: NodePort  # add type
  ports:
    - port: 443
      targetPort: 8443
      nodePort: 30000  # add nodePort
///
sh> kubectl apply -f kubernetes-dashboard.yaml
sh> kubectl get pods,svc -n kubernetes-dashboard
sh> kubectl logs -f kubernetes-dashboard-7bf575b6d-vdwvj -n kubernetes-dashboard

# browser
## chrome.exe --test-type --ignore-certificate-errors
## open https://k8s-master:30000
```

### 7.2 创建Dashboard认证令牌（YAML文件，推荐）

```bash
# su - root
# master
sh> tee kubernetes-dashboard-admin.yaml <<-EOF
apiVersion: v1
kind: ServiceAccount
metadata:
  name: dashboard-admin
  namespace: kube-system
---
kind: ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1beta1
metadata:
  name: dashboard-admin
subjects:
  - kind: ServiceAccount
    name: dashboard-admin
    namespace: kube-system
roleRef:
  kind: ClusterRole
  name: cluster-admin
  apiGroup: rbac.authorization.k8s.io
EOF
sh> kubectl apply -f kubernetes-dashboard-admin.yaml
sh> kubectl get secret -n kube-system
sh> kubectl describe secret dashboard-admin-token-xql9j -n kube-system
```

### 7.3 创建Dashboard认证令牌（命令参数，了解）

```bash
# su - root
# master
sh> kubectl create serviceaccount dashboard-admin -n kube-system
sh> kubectl create clusterrolebinding  dashboard-admin --clusterrole=cluster-admin --serviceaccount=kube-system:dashboard-admin
sh> kubectl describe secrets -n kube-system $(kubectl -n kube-system get secret | awk '/dashboard-admin/{print $1}')
```

## 8. 普通用户使用kubectl命令工具

```bash
# su - admin
# admin.conf
sh> mkdir -p $HOME/.kube
sh> sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sh> sudo chown $(id -u):$(id -g) $HOME/.kube/config

# add admin to docker group
sh> sudo usermod -aG docker admin  # relogin

# test
sh> kubectl get nodes
sh> kubectl get pods,svc -n kube-system
```

## 9. Nginx示例

```bash
# su - admin
sh> tee front-nginx-ds.yml <<-EOF
apiVersion: v1
kind: Namespace
metadata:
  name: hello-test
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  namespace: hello-test
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: s1:5000/library/nginx:1.16
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
  namespace: hello-test
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - port: 80
      nodePort: 30080
EOF
sh> #kubectl delete -f front-nginx-ds.yml
sh> kubectl create -f front-nginx-ds.yml
sh> kubectl get deployment -o wide
sh> kubectl get service -o wide
sh> kubectl get pod
```

