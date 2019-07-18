# 主要内容
- SPARK 案例,
- SPARK SQL 案例, 
- PYSPARK (PYTHON SPARK) 实用

阅读前先看文档

- https://databricks.com/blog/2018/07/19/simplify-advertising-analytics- click-prediction-with-databricks-unified-analytics-platform.html 

- 课后阅读：Spark SQL, DataFrames and Datasets Guide 
  https://spark.apache.org/docs/latest/sql-programming-guide.html 

- 后期查询有中文版本参考： http://spark.apachecn.org/docs/cn/2.2.0/sql-programming-guide.html


Get prestoDB PrestoDB是开放资源，由Facebook开发 docker container退出： 

```
wget https://repo1.maven.org/maven2/com/facebook/presto/presto-cli/0.183/presto-cli-0.183- executable.jar
mv presto-cli-0.183-executable.jar presto.jar 
chmod +x presto.jar 
./presto.jar --server localhost:8080 --catalog hive --schema default 

presto:default> select * from pokes limit 10; 
foo | bar 
-----+--------- 
238 | val_238
86 | val_86 
311 | val_311 
27 | val_27 
165 | val_165 
409 | val_409 
255 | val_255 
278 | val_278 
98 | val_98 
484 | val_484 
(10 rows)
```

## 安装Mysql 数据库:
打开网页： 
https://dev.mysql.com/downloads/repo/yum/ 
下载REDHEAD7 RPM 包

```
cd ~
// 下载RPM 包：
wget https://dev.mysql.com/get/mysql80-community-release-el7-1.noarch.rpm

// 安装RPM包：
sudo rpm -ivh mysql80-community-release-el7-1.noarch.rpm
// 关掉mysqld服务：
sudo service mysqld stop
// 设置所有用户都可登陆：

sudo systemctl set-environment MYSQLD_OPTS="--skip-grant-tables"
//开启mysqld服务：
sudo service mysqld start	5

-bash-4.2$ mysql
Welcome to the MySQL monitor. Commands end with ; or \g. Your MySQL connection id is 7
Server version: 8.0.12 MySQL Community Server - GPL

Copyright (c) 2000, 2018, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its affiliates. Other names may be trademarks of their respective owners.
Type 'help;' or '\h' for help. Type '\c' to clear the current input statement. mysql> show databases;
+--------------------+
| Database	|
+--------------------+
| information_schema |
| mysql	|
| performance_schema |
| sys	|
+--------------------+
4 rows in set (0.00 sec)

mysql>
```

## Spark SQL

Spark SQL将关系处理与Spark的函数式编程集成于一体。

Spark SQL模糊了RDD和关系表之间的界限。 它通过与Spark DataFrame API. DataFrame API和Datasets API是与Spark SQL交互的方式。

使用Spark SQL，Apache Spark可为更多用户提供服务，且对当前版本进行优化。 Spark SQL提供了DataFrame API，可以对外部数据源和Spark的内置分布式集合执行关系操作。 它引入了名为Catalyst的可扩展优化器，因为其有助于支持大数据中的各种数据源和算法。
