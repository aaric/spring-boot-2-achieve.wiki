![Docker Logo](https://github.com/aaric/spring-boot-2-achieve/raw/master/docs/images/pipeline-docker.png)

> Docker 是一个开源的应用容器引擎，让开发者可以打包他们的应用以及依赖包到一个可移植的镜像中，然后发布到任何流行的 Linux或Windows 机器上，也可以实现虚拟化。

## Docker Compose
1. 编辑docker-compose.yml文件，例如：mysql5.7
```bash
sh> sudo mkdir -p /data/docker/rc.d
sh> sudo vim /data/docker/rc.d/docker-compose-mysql7.yml
///vim
version: '3'
services:
  db_mysql:
    image: mysql:5.7
    container_name: mysql7
    ports:
      - 3306:3306
///
```

2. 设置容器开机启动
```bash
sh> sudo vim /etc/rc.d/rc.local
///vim
/usr/local/bin/docker-compose -f /data/docker/rc.d/docker-compose-mysql7.yml up -d
///
sh> sudo chmod +x /etc/rc.d/rc.local #小坑，默认无x权限
```

(待完善...)