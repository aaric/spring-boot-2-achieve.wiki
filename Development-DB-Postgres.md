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
sql> CREATE DATABASE testdb;
sql> CREATE USER testdb WITH PASSWORD 'testdb';
sql> GRANT ALL ON DATABASE testdb TO testdb;
sql> GRANT ALL ON ALL TABLES IN SCHEMA public TO testdb;

-- 2. 创建NS并授权
sql> CREATE SCHEMA basic AUTHORIZATION testdb;

-- 3. 重置log表序列start
sql> ALTER SEQUENCE log_id_seq RESTART WITH 1;
```


## 3. 解决PostgreSQL时区问题
3.1 Command
```sql
sql> SET timezone='PRC';  # +08:00
sql> SHOW timezone;
```

3.2 修改postgresql.conf文件
```bash
sh> sudo vim /var/lib/docker/volumes/db-postgres-10-data/_data/postgresql.conf
///vim
log_timezone = 'PRC'
timezone = 'PRC'
///
sh> docker-compose restart
```