![Kubeadm Flannel](https://github.com/aaric/spring-boot-2-achieve/raw/master/docs/images/pipeline-kubernetes.png "Kubernetes")

> kubernetes，简称K8s，是用8代替8个字符“ubernete”而成的缩写。Kubernetes的目标是让部署容器化的应用简单并且高效（powerful），Kubernetes提供了应用部署，规划，更新，维护的一种机制。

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

# k8s-master
sh> vim /etc/chrony.conf
///vim
server ntp.aliyun.com iburst
server time.windows.com iburst

allow 192.168.0.0/16
///
sh> systemctl enable chronyd && systemctl start chronyd
sh> chronyc sources -v

# k8s-node01, k8s-node02...
sh> vim /etc/chrony.conf
///vim
server k8s-master iburst
///
sh> systemctl enable chronyd && systemctl start chronyd
sh> chronyc sources -v
```

### 1.6 将桥接的IPv4流量传递到iptables

> **科普小知识：iptables的“四表五链”**  
> Filter表：过滤数据包  
> NAT表：用于网络地址转换(IP、端口)  
> Mangle表：修改数据包的服务类型、TTL、并且可以配置路由实现QOS  
> Raw表：决定数据包是否被状态跟踪机制处理  
> INPUT链——进来的数据包应用此规则链中的规则  
> OUTPUT链——外出的数据包应用此规则链中的规则  
> FORWARD链——转发数据包时应用此规则链中的规则  
> PREROUTING链——对数据包作路由选择前应用此链中的规则  
> POSTROUTING链——对数据包作路由选择后应用此链中的规则

```bash
# su - root
# ipv6
sh> tee -a /etc/sysctl.conf <<-EOF
net.ipv6.conf.all.disable_ipv6 = 0
net.ipv6.conf.default.disable_ipv6 = 0
net.ipv6.conf.lo.disable_ipv6 = 0
EOF
sh> sysctl -p

# ip6tables
sh> tee /etc/sysctl.d/k8s.conf <<-EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF
sh> #sysctl --system
sh> sysctl -p /etc/sysctl.d/k8s.conf

# FQA - CentOS7.6Ignore
## sysctl: cannot stat /proc/sys/net/bridge/bridge-nf-call-ip6tables: No such file or directory
## sysctl: cannot stat /proc/sys/net/bridge/bridge-nf-call-iptables: No such file or directory
sh> modprobe br_netfilter
sh> tee /etc/rc.sysinit <<-EOF
#!/bin/bash
for file in /etc/sysconfig/modules/*.modules ; do
[ -x $file ] && $file
done
EOF
sh> tee /etc/sysconfig/modules/br_netfilter.modules <<-EOF
modprobe br_netfilter
EOF
sh> chmod 755 /etc/sysconfig/modules/br_netfilter.modules
sh> lsmod | grep br_netfilter
```

## 2. 部署Docker环境

### 2.1 使用yum安装Docker社区版本

```bash
# su - root
sh> yum install yum-utils device-mapper-persistent-data lvm2 -y
sh> yum-config-manager --add-repo http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
sh> yum list docker-ce --showduplicates | sort -r
sh> yum install docker-ce-18.06.3.ce -y
sh> systemctl enable docker && systemctl start docker
```

### 2.2 配置阿里云Docker镜像加速地址

```bash
# su - root
# registry of 163 -> http://hub-mirror.c.163.com
# registry of daocloud -> http://f1361db2.m.daocloud.io
# registry of aliyun -> https://byw3o6sg.mirror.aliyuncs.com
sh> mkdir -p /etc/docker && tee /etc/docker/daemon.json <<-EOF
{
  "registry-mirrors": ["http://hub-mirror.c.163.com"],
  "exec-opts": ["native.cgroupdriver=systemd"]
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
sh> yum list kubeadm --showduplicates | sort -r
sh> yum install kubeadm-1.16.3 kubelet-1.16.3 kubectl-1.16.3 -y  # 1.16.3
sh> systemctl enable kubelet
```

## 4. 部署Master节点

```bash
# su - root
# k8s-master, reinit by 'kubeadm reset'
## init
sh> kubeadm config images list
sh> kubeadm init \
  --kubernetes-version=v1.16.3 \
  --image-repository=registry.aliyuncs.com/google_containers \
  --service-cidr=10.1.0.0/16 \
  --pod-network-cidr=10.244.0.0/16 \
  --apiserver-advertise-address=192.168.56.200 \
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

# k8s-node01, k8s-node02...
sh> mkdir -p $HOME/.kube
sh> sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sh> sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

## 5. 部署Flannel网络（CNI）

```bash
# su - root
# k8s-master
sh> wget https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml
sh> sed -i 's/quay.io\/coreos/ik8share/g' kube-flannel.yml
sh> docker pull ik8share/flannel:v0.11.0-amd64  # for all nodes pull
sh> kubectl apply -f kube-flannel.yml
sh> kubectl get pods -n kube-system
```

## 6. 部署Node节点

```bash
# su - root
# join
## k8s-node01, k8s-node02...
## kubeadm join <master-ip>:<master-port> --token <token> --discovery-token-ca-cert-hash sha256:<hash>
sh> kubeadm join 192.168.56.200:6443 --token udjuee.6cpdkfvbzrnuq06l \
  --discovery-token-ca-cert-hash sha256:452eb01ed8914fec7cc508912c09f4247ac902273903119982fde85377261de2 \
  --ignore-preflight-errors=Swap
sh> kubectl get nodes
sh> kubectl get pods --all-namespaces

# status
## k8s-master
sh> kubectl get nodes

# **delete**
## k8s-master
sh> kubectl drain k8s-node0x --delete-local-data --force --ignore-daemonsets
sh> kubectl delete node k8s-node0x
## k8s-node0x
sh> rm -f /etc/kubernetes/kubelet.conf
sh> rm -f /etc/kubernetes/pki/ca.crt
sh> netstat -ntpl | grep 10250  # kill -9 ${pid}
```

## 7. 部署Web UI（Dashboard）

### 7.1 创建Dashboard

```bash
# su - root
# k8s-master
sh> wget -O kubernetes-dashboard.yaml https://raw.githubusercontent.com/kubernetes/dashboard/v2.0.0-beta5/aio/deploy/recommended.yaml
sh> sed -i 's/k8s.gcr.io/ik8share/g' kubernetes-dashboard.yaml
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
sh> kubectl logs -f kubernetes-dashboard-6b86b44f87-zrk8x -n kubernetes-dashboard

# browser
## chrome.exe --test-type --ignore-certificate-errors
## open https://linux7-1:30000
```

### 7.2 创建Dashboard认证令牌（YAML文件，推荐）

```bash
# su - root
# k8s-master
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
# k8s-master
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

## 9. 熟悉kubectl实用命令

### 9.1 k8s cluster info

```bash
# su - admin
sh> kubectl cluster-info
```

### 9.2 k8s component status

```bash
# su - admin
sh> kubectl get componentstatuses
```

### 9.3 k8s node info

```bash
# su - admin
sh> kubectl get nodes
```

### 9.4 kubectl create

```bash
# create
sh> kubectl create deployment nginx --image=nginx:1.14.2
sh> kubectl expose deployment nginx --port=80 --type=NodePort
sh> kubectl get pods,svc

# delete
sh> kubectl delete deployment nginx
sh> kubectl delete service nginx
```

### 9.5 yaml

#### 9.5.1 Pod

```bash
# su - admin
sh> tee hello-world-pod.yaml <<-'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: hello-world
spec:
  restartPolicy: OnFailure
  containers:
    - name: hello-world
      image: centos:7.6.1810
      command: ["/bin/echo", "hello", "word"]
EOF
sh> kubectl create -f hello-world-pod.yaml
sh> kubectl get pod hello-world
sh> kubectl get pod hello-world --output yaml  # json
sh> kubectl get pods hello-world --output=go-template --template={{.status.phase}}
sh> kubectl describe pod hello-world
sh> kubectl logs hello-world
sh> kubectl delete pod hello-world
sh> kubectl delete pod --all
sh> kubectl replace -f hello-world-pod.yaml --force
```

#### 9.5.2 Secret

```bash
# su - admin
# secret
# @see https://kubernetes.io/zh/docs/concepts/containers/images/
sh> docker login -u ik8share
sh> export DOCKER_CFG_DATA=`cat ~/.docker/config.json | base64 -w 0`
sh> tee image-pull-secret.yaml <<-EOF
apiVersion: v1
kind: Secret
metadata:
  name: ik8share-secret
data:
  .dockerconfigjson: ${DOCKER_CFG_DATA}
type: kubernetes.io/dockerconfigjson
EOF
sh> kubectl create -f image-pull-secret.yaml

# pull
sh> tee image-busybox-pod.yaml <<-EOF
apiVersion: v1
kind: Pod
metadata:
  name: busybox
spec:
  containers:
    - name: busybox
      image: ik8share/busybox
  imagePullSecrets:
    - name: ik8share-secret
EOF
sh> kubectl create -f image-busybox-pod.yaml
sh> kubectl get pod busybox -o wide
```

#### 9.5.3 Pod Env

```bash
# su - admin
sh> tee hello-env-pod.yaml <<-'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: hello-env
spec:
  restartPolicy: OnFailure
  containers:
    - name: hello-env
      image: centos:7.6.1810
      env:
        - name: MSG_HELLO
          value: "hello world"
        - name: POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
      command: ["/bin/sh", "-c"]
      args: ["/bin/echo \"${MSG_HELLO} from ${POD_NAME}\""]
EOF
sh> kubectl create -f hello-env-pod.yaml
sh> kubectl logs -f hello-env
```

#### 9.5.4 Pod Volume

```bash
# su - admin
sh> tee hello-volume-pod.yaml <<-EOF
apiVersion: v1
kind: Pod
metadata:
  name: hello-volume
spec:
  restartPolicy: OnFailure
  containers:
    - name: hello-volume
      image: centos:7.6.1810
      command: ["/bin/bash", "-c", "echo \"hello world\" >> /data/hello"]
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      hostPath:
        path: /tmp
EOF
sh> kubectl apply -f hello-volume-pod.yaml
sh> kubectl get pod hello-volume -o wide
```

#### 9.5.5 Query

```bash
# su - admin
sh> kubectl get event
sh> kubectl describe pod nginx-59d7cd6545-gn8gx
sh> kubectl logs -f nginx-59d7cd6545-gn8gx
sh> kubectl get pod nginx-59d7cd6545-gn8gx \
  --template="{{range .status.containerStatueses}}{{.lastState.terminated.messge}}{{end}}"
sh> kubectl exec nginx-59d7cd6545-gn8gx -- date
sh> kubectl exec -it nginx-59d7cd6545-gn8gx /bin/bash
```

#### 9.5.6 Replication Controller

```bash
# su - admin
sh> tee nginx-rc.yaml <<-EOF
apiVersion: v1
kind: ReplicationController
metadata:
  name: nginx
spec:
  replicas: 2
  selector:
    app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.14.2
          ports:
            - containerPort: 80
EOF
sh> kubectl apply -f nginx-rc.yaml
sh> kubectl get replicationcontroller nginx
sh> kubectl get pod --selector app=debug --label-columns app
sh> kubectl label pod nginx-27x6d app=nginx --overwrite
sh> kubectl scale rc nginx --replicas=3
sh> kubectl delete rc nginx
```

#### 9.5.7 Horizontal Pod Autoscaler

```bash
# su - admin
sh> tee nginx-hpa.yaml <<-EOF
apiVersion: v1
kind: ReplicationController
metadata:
  name: nginx
spec:
  replicas: 2
  selector:
    app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.14.2
          ports:
            - containerPort: 80
---
apiVersion: autoscaling/v1
kind: HorizontalPodAutoscaler
metadata:
  name: nginx
spec:
  scaleTargetRef:
    kind: ReplicationController
    name: nginx
  minReplicas: 1
  maxReplicas: 10
  targetCPUUtilizationPercentage: 50
EOF
sh> kubectl apply -f nginx-hpa.yaml
sh> kubectl get hpa nginx
```

#### 9.5.8 Rolling Update

```bash
# su - admin
sh> tee nginx-v1-rc.yaml <<-EOF
apiVersion: v1
kind: ReplicationController
metadata:
  name: nginx-v1
spec:
  replicas: 3
  selector:
    app: web
    version: v1
  template:
    metadata:
      labels:
        app: web
        version: v1
    spec:
      containers:
        - name: nginx
          image: nginx:1.14.2
          ports:
            - containerPort: 80
              protocol: TCP
EOF
sh> kubectl apply -f nginx-v1-rc.yaml
sh> kubectl get rc nginx
sh> kubectl get pods --selector app=web
sh> tee nginx-v2-rc.yaml <<-EOF
apiVersion: v1
kind: ReplicationController
metadata:
  name: nginx-v2
spec:
  replicas: 3
  selector:
    app: web
    version: v2
  template:
    metadata:
      labels:
        app: web
        version: v2
    spec:
      containers:
        - name: nginx
          image: nginx:1.14.2
          ports:
            - containerPort: 80
              protocol: TCP
EOF
sh> kubectl rollout nginx-v1 -f nginx-v2-rc.yaml --update-period=10s
sh> kubectl delete -f nginx-v1-rc.yaml  # delete by v1
# rollout
sh> kubectl create deployment nginx --image=nginx:1.14.0  # create
sh> kubectl set image deployment/nginx nginx=nginx:1.14.2  # update
sh> kubectl rollout undo deployment/nginx  # rollback
sh> kubectl rollout history deployment/nginx  # history
sh> kubectl rollout status deploy/nginx  # validate
```
