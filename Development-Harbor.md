![Harbor](https://github.com/aaric/spring-boot-2-achieve/raw/master/docs/images/pipeline-harbor.png)

> Harbor是一个用于存储和分发Docker镜像的企业级Registry服务器。

1. Install Docker Compose
```bash
# https://docs.docker.com/compose/install/
# 1. Run this command to download the current stable release of Docker Compose:
sh> sudo curl -L "https://github.com/docker/compose/releases/download/1.24.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
# 2. Apply executable permissions to the binary:
sh> sudo chmod +x /usr/local/bin/docker-compose
# 3. Show docker compose version:
sh> sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
sh> docker-compose --version
```

2. 安装与配置
```bash
sh> sudo usermod -aG docker harbor
sh> sudo tar -xvf harbor-offline-installer-v1.8.6.tgz -C /opt
sh> sudo mv /opt/harbor /opt/harbor-1.8.6
sh> sudo mkdir -p /data/harbor
sh> sudo vim /opt/harbor-1.8.6/harbor.yml
///vim
hostname: linux7-2
http:
  port: 5000
harbor_admin_password: admin
data_volume: /data/harbor
///
sh> cd /opt/harbor-1.8.6
sh> sudo ./install.sh
```

3. 更新配置信息
```bash
sh> cd /opt/harbor-1.8.6
sh> sudo ./prepare #更新YML配置文件，需要重启
sh> sudo docker-compose down -v #必须在/opt/harbor-1.8.6目录下面执行down/up命令
sh> sudo docker-compose up -d
```

4. 指定Registry仓库配置
```bash
sh> sudo vim /etc/docker/daemon.json
///vim
{
  "registry-mirrors": ["http://hub-mirror.c.163.com"],
  "insecure-registries": ["http://linux7-2:5000"]
}
sh> sudo systemctl daemon-reload
sh> sudo systemctl restart docker
///
```

5. 上次本地镜像到Registry仓库

- 编辑Dockerfile文件
```dockerfile
# CentOS 7 with JDK 8
# Author: Aaric
# Version: 1.0
# Build: docker build -t local/centos7-jdk8:1.0 .
# Shell: docker run --name jdk8 -it local/centos7-jdk8:1.0 /bin/bash
FROM centos:7.6.1810

MAINTAINER Aaric

RUN mkdir /usr/java

ENV JAVA_HOME /usr/java/jdk1.8.0_172
ENV PATH $PATH:$JAVA_HOME/bin

ADD jdk-8u172-linux-x64.tar.gz /usr/java
```

- 执行Push操作
```bash
# 使用Dockerfile编译镜像
sh> sudo docker build -t local/centos7-jdk8:latest -t local/centos7-jdk8:1.0 .

# 测试Dockerfile镜像
sh> sudo docker run --name jdk8 -it local/centos7-jdk8 /bin/bash
root> java -version

# 公共镜像只能由admin维护
sh> sudo docker tag local/centos7-jdk8:1.0 linux7-2:5000/library/centos7-jdk8
sh> sudo docker tag local/centos7-jdk8:1.0 linux7-2:5000/library/centos7-jdk8:1.0
sh> sudo docker push linux7-2:5000/library/centos7-jdk8
sh> sudo docker push linux7-2:5000/library/centos7-jdk8:1.0

# 普通用户只能推送私有镜像到自己的项目目录
sh> sudo docker tag local/centos7-jdk8:1.0 linux7-2:5000/dev/centos7-jdk8
sh> sudo docker tag local/centos7-jdk8:1.0 linux7-2:5000/dev/centos7-jdk8:1.0
sh> sudo docker push linux7-2:5000/dev/centos7-jdk8
sh> sudo docker push linux7-2:5000/dev/centos7-jdk8:1.0 #latest=1.0
```


---
附录一：解决`docker login linux7-2:5000`登录问题
```bash
##################################################
# Tips: Error response from daemon: Get https... #
# Pwd File: /root/.docker/config.json            #
##################################################
sh> sudo vim /usr/lib/systemd/system/docker.service
///vim
ExecStart=/usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock --insecure-registry=linux7-2:5000
///
sh> sudo systemctl daemon-reload
sh> sudo systemctl restart docker
```
