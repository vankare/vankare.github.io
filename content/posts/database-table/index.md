+++
date = 2026-11-26
title = "MySQL基础与库、表操作"
description = ""
slug = ""
authors = []
tags = ["数据库"]
series = ["MySQL"]
featuredImage = "assets/cover.png"
toc = true
+++


# 1 认识 MySQL
## 1.1 MySQL 是什么
`MySQL` 是一个 C/S 网络服务，服务端叫 `mysqld`，客户端叫 `mysql`。

客服端负责将用户执行的 SQL 语句发送给服务端。服务端负责解析 SQL 语句、执行并返回结果，服务端才是真正干活的。

数据库的本质是一个目录，在linux下，位于 `/var/lib/mysql/`。


mysql 是一个关系型数据库，一个表为一个关系。表的本质就是数据库目录下的二进制文件。

msyql是一个网络服务，也需要IP、Port等，客户端、服务端配置文件在： `/etc/mysql/mysql.conf.d`。
## 1.2 为什么不直接用文件操作
首先，数据库本身是基于文件系统的。

数据库在文件系统上增加了安全管理，索引查询优化，对外提供统一的API接口。

避免了安全问题、海量数据增删查改效率低、反复写文件操作的麻烦。

特别是一些特殊的查询操作，如：查询以 `99` 开头的IP地址。
## 1.3 三层结构
![mysqld三层结构](https://i-blog.csdnimg.cn/direct/a6151bb86d06470f9f39668f38dd55c6.png)
站在网络服务的角度看：

- 应用层：客户端。
- 表示层：负责SQL解析优化的Parser（解析器） + Optimizer（优化器） + SQL Interface（部分）。
- 会话层：连接池。

真正干活的是存储引擎。

- InoDB：默认，最流向，支持事务、行锁。
-  MyISAM 也常用不支持事务，但读速快。

## 1.4 SQL 语句分类
| 分类 | 全称 | 作用 | 常见命令 |
| ---- | ------------ | ---- | -------- |
| DDL | 数据定义语言 | 定义结构（库、表、列的骨架） | `CREATE`，`ALTER`，`DROP` |
| DML | 数据操纵语言 | 操纵数据内容（表中的具体记录） | `INSERT`，`DELETE`，`UPDATE`，`SELECT` |
| DCL | 数据控制语言 | 控制权限和事务 | `GRANT`，`REVOKE`，`COMMIT` |


# 2 库的操作
## 2.1 增
创建数据库：
```sql
create databases [if not exists] db_name [character set utf8mb4] [collate utf8mb4_unicode_ci];
```

`character set`指定字符集，这里采用的`utf8mb4`是utf8的阉割版。

`collate`指定校验集，`utf8mb4_unicode_ci`：
- `utf8mb4`：字符集
- `unicode`：基于 Unicode 标准规则做比较，语言通用性最好
- `ci` = **case‑insensitive 大小写不敏感**

不指定字符集和校验集时，默认使用mysql配置文件中的。

字符集用于编码存储时的编码；校验集用于排序、比较，相当于读时的解码。

查看全部字符集：`show character set`；查看全部校验集：`show collation`。

## 2.2 查
查看有哪些数据库：
```sql
show databases;
```

查看数据库的创建语句：
```sql
show create database db_name;
```

查看当前所使用的数据库：
```sql
select database();
```

## 2.3 删
删除数据库：
```sql
drop database [if exists] db_name
```
**注意**：数据库的任何删除、修改都要特别小心。

## 2.4 改
修改数据库的字符集、校验集：
```sql
alter database db_name [character set character_name] [collate collate_name];
```

新版本没有库改名的语法，可以通过备份还原的方式实现。
## 2.5 备份与还原
备份使用的工具是 `mysqldump`，该工具运行在shell中，而不是`msyql`客户端。

```bash
mysqldump -P3306 -u root -p -B 数据库名 > 数据库备份存储的文件路径
```
- -P：指定端口。
- -p：指定密码。
- -B：恢复时会建库。

指定备份特定的表：
```bash
mysqldump -u root -p 数据库名 表名1 表名2 > D:/mytest.sql
```

**注意**： -B 选项不能与指定表名一起使用。

---

还原操作在mysql客户端中操作：
```sql
msyql> source /home/root/test.sql；
```


# 3 表的操作
这里的操作都是操作表结构的，不是表内容。

操作表之前需要使用 `use da_name` 选择数据库。
## 3.1 增
创建表：
```sql
create table [if not exists] tb_name(
field1 datatype,
field2 datatype,
field3 datatype
) character set 字符集 collate 校验规则 engine 存储引擎;
```

创建表的本质就是在库目录下创建文件，如果是 `MyISAM`，则会是 `users_378.sdi  users.MYD  users.MYI`。`InoDB`在8.0版本前为两个，8.0后为一个 `users.ibd` 文件。
## 3.2 查
查看该库下有哪些表：
```sql
show tables;
```

查看表结构：
```sql
desc tb_name;
```

查看建表语句：
```sql
show create table tb_name;
```
## 3.3 删
删除表：
```sql
drop table tb_name;
```

删除某一行：
```sql
alter table tb_name drop col_name;
```

## 3.4 改
新增列：
```sql
alter table tb_name add col_name 约束 注释;
```

修改表名：
```sql
alter table tb_name rename to new_name
```
类似于 `mv` 命令。

修改列名：
```sql
alter table tb_name change col_name new_name 类型 约束;
```
***这里必须要写明完整类型、约束***，因为change是直接覆盖原来类型。

修改列属性：
```sql
alter table tb_name col_name 类型 约束；
```
`change` 和 `modify`的唯一区别就是 `change` 能修改列名。
