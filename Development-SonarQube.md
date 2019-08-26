![SonarQube](https://github.com/aaric/spring-boot-2-achieve/raw/master/docs/images/pipeline-sonarqube.png)

> SonarQube（曾用名Sonar）是一个开源的代码质量管理系统。在DevOps理念中，CI/CD毫无疑问是最重要的一环，而代码质量检查则是CI中必不可少的一步。

1. Docker使用MySQL7数据库
```bash
sh> sudo docker pull mysql:5.7
sh> sudo docker run --name mysql7 -p 3306:3306 -e MYSQL_ROOT_PASSWORD=yourpassword -d mysql:5.7
sh> sudo docker exec -it mysql7 /bin/bash
```

2. 创建数据库
```sql
sql> create database sonar default charset utf8 collate utf8_general_ci;
sql> grant all privileges on sonar.* to 'sonar'@'%' identified by 'sonar' with grant option;
sql> flush privileges;
```

3. 解除系统限制
```bash
sh> su -
# [1]: max file descriptors [4096] for elasticsearch process is too low, increase to at least [65535]
sh> vim /etc/security/limits.conf
///vim
* soft nofile 65536
* hard nofile 131072
* soft nproc 2048
* hard nproc 4096
///
# [2]: max virtual memory areas vm.max_map_count [65530] is too low, increase to at least [262144]
sh> vim /etc/sysctl.conf
///vim
vm.max_map_count = 262144
///
sh> sysctl -p
```

4. 安装与配置
```bash
sh> sudo unzip sonarqube-7.8.zip -d /opt
sh> sudo chown -R admin:admin /opt/sonarqube-7.8
sh> vim /opt/sonarqube-7.8/conf/sonar.properties
///vim
sonar.jdbc.username=sonar
sonar.jdbc.password=sonar

sonar.jdbc.url=jdbc:mysql://localhost:3306/sonar?useUnicode=true&characterEncoding=utf8&rewriteBatchedStatements=true&useConfigs=maxPerformance&useSSL=false
///
sh> /opt/sonarqube-7.8/bin/linux-x86-64/sonar.sh start #访问端口：9000
sh> tail -f /opt/sonarqube-7.8/logs/sonar.log
```

5. 开机启动设置
```bash
sh> sudo vim /usr/lib/systemd/system/sonar.service
///vim
[Unit]
Description=SonarQube Service
After=syslog.target network.target

[Service]
Type=forking
User=admin
Group=admin
ExecStart=/opt/sonarqube-7.8/bin/linux-x86-64/sonar.sh start
ExecStop=/opt/sonarqube-7.8/bin/linux-x86-64/sonar.sh stop
Restart=always
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
///
sh> sudo systemctl daemon-reload
sh> sudo systemctl start sonar
```

6. Notes
    - SonarQube7.8不推荐配置MySQL；
    - SonarQube7.9开始将强制要求使用JDK11；
    - SonarQube规划使用PostgreSQL9.6+；
    - SonarQube7.8中文插件：[sonar-l10n-zh-plugin-1.28](https://github.com/SonarQubeCommunity/sonar-l10n-zh/releases/download/sonar-l10n-zh-plugin-1.28/sonar-l10n-zh-plugin-1.28.jar)。
