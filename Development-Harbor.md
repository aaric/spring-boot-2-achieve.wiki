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
sh> sudo tar -xvf harbor-offline-installer-v1.8.2.tgz -C /opt
sh> sudo mv /opt/harbor /opt/harbor-1.8.2
sh> sudo mkdir -p /data/harbor
sh> sudo vim /opt/harbor-1.8.2/harbor.yml
///vim
hostname: linux7-2
http:
  port: 5000
harbor_admin_password: admin
data_volume: /data/harbor
///
sh> cd /opt/harbor-1.8.2
sh> sudo ./install.sh
sh> sudo ./prepare #更新YML配置文件，需要重启
```