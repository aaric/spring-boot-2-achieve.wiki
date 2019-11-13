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
sh> mkdir -p /data/docker/container/db_postgres_10/data
sh> tee docker-compose.yml <<-'EOF'
version: '3'
services:
  db_postgres_10:
    restart: always
    image: postgres:10.10
    environment:
      POSTGRES_PASSWORD: postgres
      PGDATA: /var/lib/postgresql/data/pgdata
    volumes:
      - /data/docker/container/db_postgres_10/data:/var/lib/postgresql/data/pgdata
    ports:
      - 5432:5432
EOF
# 初始化PostgreSQL
sh> docker-compose up -d  # start
# 初始化容器命名规则：<directory_name>_<tag_name>
sh> docker exec -it db_postgres_10_db_postgres_10_1 psql -U postgres  # psql
# 销毁容器
sh> docker-compose down -v  # destory
```


## 2. 解决PostgreSQL时区问题
2.1 Command
```sql
sql> SET timezone='PRC';  # +08:00
sql> SHOW timezone;
```

2.2 postgresql.conf
```bash
sh> sudo vim /data/docker/container/db_postgres_10/data/postgresql.conf
///vim
log_timezone = 'PRC'
timezone = 'PRC'
///
sh> docker-compose restart
```