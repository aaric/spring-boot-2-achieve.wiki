![Git Logo](https://github.com/aaric/spring-boot-2-achieve/raw/master/docs/images/pipeline-git.png)

> Git是一个开源的分布式版本控制系统，可以有效、高速地处理从很小到非常大的项目版本管理。

1. 创建数据库
```sql
sql> create database gogs default charset utf8 collate utf8_general_ci;
sql> grant all privileges on gogs.* to 'gogs'@'%' identified by 'gogs' with grant option;
sql> flush privileges;
```
 
2. 创建系统用户
```bash
sh> sudo groupadd git
sh> sudo useradd git -g git
```
 
3. 安装与启动
```bash
sh> sudo tar -zxvf gogs_0.11.86_linux_amd64.tar.gz -C /opt
sh> sudo mv /opt/gogs /opt/gogs-0.11.86
sh> sudo chown -R git:git /opt/gogs-0.11.86
sh> sudo mkdir -p /data/gogs-repositories
sh> sudo chown -R git:git /data/gogs-repositories
sh> /opt/gogs-0.11.86/gogs web
```
 
4. 设置开机启动
```bash
# cat /opt/gogs-0.11.86/scripts/systemd/gogs.service
sh> sudo vim /usr/lib/systemd/system/gogs.service
///vim
[Unit]
Description=Gogs Service
After=syslog.target
After=network.target
#After=mysqld.service
 
[Service]
Type=simple
User=git
Group=git
WorkingDirectory=/opt/gogs-0.11.86
ExecStart=/opt/gogs-0.11.86/gogs web
Restart=always
Environment=USER=git HOME=/home/git
 
[Install]
WantedBy=multi-user.target
///
sh> sudo systemctl daemon-reload
sh> sudo systemctl start gogs
```
 
4. 配置与重启
```bash
sh> su - git
sh> vim /opt/gogs-0.11.86/custom/conf/app.ini
///vim
[server]
DISABLE_SSH      = true #禁用SSH克隆
 
[service]
DISABLE_REGISTRATION   = true #禁用注册
///
sh> sudo systemctl restart gogs
```
 
 
5. Nginx代理设置
```nginx
server {
    listen       443 ssl;
    server_name  git.sample.com;
 
    include /etc/nginx/ssl_sample.com.conf;
 
    location / {
        proxy_pass http://gogs_server;
        include /etc/nginx/proxy_settings.conf;
 
        if ( $request_uri ~* /avatars/ ) {
            expires 0;
        }
    }
 
    include /etc/nginx/location_40x50x.conf;
}
```
 
 
6. 附录一： 使用Docker安装部署Gogs仓库
```bash
sh> docker pull gogs/gogs
sh> mkdir -p /data/gogs
sh> docker run --name=gogs -p 10022:22 -p 10080:3000 -v /data/gogs:/data gogs/gogs
```