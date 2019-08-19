## Git: 版本控制工具


## Gradle: 自动化构建工具


## Jira: 项目管理工具


## Nexus: Maven仓库


## Jenkins: 开源CI&CD工具


## SonarQube: 代码质量管理工具
> SonarQube（曾用名Sonar）是一个开源的代码质量管理系统。
1. 创建数据库
```sql
sql> create database testdb default charset utf8mb4 collate utf8mb4_bin;
sql> create user 'testdb'@'%' identified with mysql_native_password by 'testdb';
sql> grant all privileges on testdb.* to 'testdb'@'%';
sql> flush privileges;
```

2. 解除系统限制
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

2. 安装与配置
```bash
sh> sudo unzip sonarqube-7.8.zip -d /opt/
sh> sudo chown -R admin:admin /opt/sonarqube-7.8/
sh> vim /opt/sonarqube-7.8/conf/sonar.properties
///vim
sonar.jdbc.username=sonarqube
sonar.jdbc.password=sonarqube

sonar.jdbc.url=jdbc:mysql://localhost:3306/sonarqube?useUnicode=true&characterEncoding=utf8&rewriteBatchedStatements=true&useConfigs=maxPerformance&useSSL=false
///
sh> /opt/sonarqube-7.8/bin/linux-x86-64/sonar.sh start
sh> tail -f /opt/sonarqube-7.8/logs/sonar.log
```

3. Notes
    - SonarQube7.8不推荐配置MySQL；
    - SonarQube7.9开始将强制要求使用JDK11。


## Docker: 应用容器引擎


## Harbor: Docker Registry Server