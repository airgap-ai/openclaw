---
name: database-basics
description: Database operations for MySQL, PostgreSQL, and SQLite including queries, backup, and maintenance
metadata:
  clawdbot:
    emoji: 🗄️
---

# Database Basics - 数据库基础操作

## MySQL

```bash
# 登录
mysql -u root -p

# 导出数据库
mysqldump -u root -p database_name > backup.sql

# 导入数据库
mysql -u root -p database_name < backup.sql
```

### 常用 SQL
```sql
-- 查看所有数据库
SHOW DATABASES;

-- 创建数据库
CREATE DATABASE mydb CHARACTER SET utf8mb4;

-- 查看表结构
DESCRIBE table_name;

-- 备份表
CREATE TABLE backup_table AS SELECT * FROM original_table;
```

## PostgreSQL

```bash
# 登录
psql -U postgres -d database_name

# 导出
pg_dump -U postgres database_name > backup.sql

# 导入
psql -U postgres -d database_name < backup.sql
```

## SQLite

```bash
# 打开数据库
sqlite3 database.db

# 导出
sqlite3 database.db .dump > backup.sql

# 导入
sqlite3 database.db < backup.sql
```
