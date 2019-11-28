![PostgreSQL](https://github.com/aaric/spring-boot-2-achieve/raw/master/docs/images/pipeline-postgres.png "Postgres")

> PostgreSQL 的 Slogan 是 "世界上最先进的开源关系型数据库"。

## 1. Docker安装PostgreSQL数据库

### 1.1 Command
```bash
# su - root
sh> mkdir -p /data/pgdata
sh> docker run --name db_postgres_10 -v /data/pgdata:/var/lib/postgresql/data \
  -p 5432:5432 -e POSTGRES_PASSWORD=postgres -d postgres:10.10
```

### 1.2 docker-compose
```bash
# su - root
## 创建数据卷
sh> docker volume ls
sh> docker volume create db-postgres-10-data
sh> docker volume inspect db-postgres-10-data
# 编写编排文件
sh> tee docker-compose.yml <<-'EOF'
version: '3'
services:
  db-postgres-10:
    restart: always
    image: postgres:10.10
    container_name: db-postgres-10
    environment:
      POSTGRES_PASSWORD: postgres
      PGDATA: /var/lib/postgresql/data/pgdata
    volumes:
      - db-postgres-10-data:/var/lib/postgresql/data/pgdata
    ports:
      - 5432:5432
volumes:
  db-postgres-10-data:
    external: true
EOF
# 初始化PostgreSQL数据库
sh> docker-compose up -d  # start
# PSQL
sh> docker exec -it db-postgres-10 psql -U postgres
# 销毁容器
sh> docker-compose down -v  # destory
```


## 2. 创建testdb数据库并授权
```sql
-- 1. 初始化
-- ERROR:  invalid locale name: "zh_CN.UTF-8"
-- locale-gen zh_CN.UTF-8
sql> CREATE DATABASE testdb
  WITH OWNER = postgres
    ENCODING = 'UTF8'
    TABLESPACE = pg_default
    LC_COLLATE = 'en_US.UTF-8'
    LC_CTYPE = 'en_US.UTF-8'
    CONNECTION LIMIT = -1
    TEMPLATE template0;
sql> CREATE USER testdb WITH PASSWORD 'testdb';
sql> \c testdb
sql> GRANT ALL ON DATABASE testdb TO testdb;
sql> GRANT ALL ON ALL TABLES IN SCHEMA public TO testdb;

-- 2. 创建NS并授权
sql> CREATE SCHEMA basic AUTHORIZATION testdb;

-- 3. 重置log表序列start
sql> ALTER SEQUENCE log_id_seq RESTART WITH 1;
```


## 3. Docker安装PGAdmin4管理平台

> 官方参考文档：https://www.pgadmin.org/docs/pgadmin4/development/container_deployment.html

```bash
# su - root
# 缓存镜像
sh> docker pull dpage/pgadmin4:4.15
# 编写编排文件
sh> tee docker-compose.yml <<-'EOF'
version: '3'
services:
  dpage-pgadmin4-4_15:
    restart: always
    image: dpage/pgadmin4:4.15
    container_name: dpage-pgadmin4-4_15
    environment:
      PGADMIN_DEFAULT_EMAIL: pgadmin@gmail.com
      PGADMIN_DEFAULT_PASSWORD: pgadmin
    ports:
      - 54321:80
EOF
# 初始化PGAdmin4管理平台
sh> docker-compose up -d  # start
# 销毁容器
sh> docker-compose down -v  # destory

# 访问管理平台
## 网址：http://<server-ip>:54321
## 账号密码：pgadmin@gmail.com/pgadmin
```


## 4. 解决PostgreSQL时区问题
4.1 Command
```sql
sql> SET timezone='PRC';  # +08:00
sql> SHOW timezone;
```

4.2 修改postgresql.conf文件
```bash
sh> sudo vim /var/lib/docker/volumes/db-postgres-10-data/_data/postgresql.conf
///vim
log_timezone = 'PRC'
timezone = 'PRC'
///
sh> docker-compose restart
```