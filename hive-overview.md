# Hive简介

Hive queries 可以汇总数据，也可对大量数据进行即席查询和分析。 Hive可扩展到100PB+。Apache Hive是与 Apache Hadoop 集成的商业智能和可视化工具的网关。 Hive支持数据库，表，SQL语言和其他用于分析数据的基础结构。

Hive 获取SQL代码后，即处理、转换代码为MapReduce程序。 MapReduce 程序在YARN框架上运行并生成结果 。
其他Hive 功能和特性：

* 允许查询、插入和追加
* 不允许更新或删除。
* 数据分为区（partitions）和桶（ buckets）
* 支持cubes、dimensions和star schemas

# Hive MetaStore

Hive metastore 存储表定义和相关元数据信息。
Hive使用对象关系映射器 (ORM) 访问关系数据库。
有用的Hive metastore数据库有：MySQL、PostgreSQL、Oracle 和 Derby 。
嵌入式 metastore 可用，但只能用于单元测试。

# HiveServer2
 
HiveServer2 (HS2) 是Hive clients可以与之通信的网关/ JDBC / ODBC端点。ODBC 允许Excel 和任何BI tool 使用Hive访问Hadoop数据。

HiveServer2 的配置参数在 **hive-site.xml** 文件中设置。

HiveServer2不支持身份验证（匿名），Kerberos，LDAP和自定义身份验证。身份验证模式使用hive.server2.authentication参数定义 **(NONE, KERBEROS, LDAP 和 CUSTOM)。NONE 是默认值**
 
HiveServer2以默认启动查询的用户身份执行查询(hive.server2.enable.doAs=true)。将此参数设置为 false 时，查询将作为HiveServer2进程运行的同一用户运行。

有多种方法可以启动 HiveServer2：
- $ $HIVE_HOME/bin/hiveserver2
- $ $HIVE_HOME/bin/hive --service hiveserver2

nohup hive --service metastore &

![image](https://user-images.githubusercontent.com/16236428/61179837-4efe1100-a63d-11e9-9cac-97b6608d3115.png)

![image](https://user-images.githubusercontent.com/16236428/61179844-6b9a4900-a63d-11e9-86d6-826f74166a5b.png)

![image](https://user-images.githubusercontent.com/16236428/61179846-7b199200-a63d-11e9-8997-c175c4fe3be7.png)

# Hive 命令行界面
应将$ HIVE_HOME / bin路径添加到Linux中的PATH环境变量中。 hive --
help选项提供hive选项列表。

在Hive CLI中， set和set-v选项将分别在hiveconf， hivevar， system和env名
称空间以及所有Hadoop属性中显示变量。
例子：

hive> set; hive> set -v;

-e选项表示在Linux命令行执行。 -S选项表示以静默方式运行。

$ hive -S -e "select * FROM mycooltab" > /tmp/mytabout
使用 set 命令查找属性值。

$ hive -S -e "set" | grep auth 35运行包含 SQL 代码的脚本文件。

$ hive -f /hscripts/myrockingquery.hql

在Hive CLI可以运行Bash shell 命令
hive> ! whoami;

在Hive CLI可以运行Hadoop dfs 命令。 可以在不先输入hadoop的情况下运
行Dfs命令。

hive> dfs -ls /user;

Beeline 连接到Hive Server2 instance。 Hive clients 连接到HiveServer instance.

# 处理Hive SQL语句

Hive是基于Hadoop提供SQL接口和关系模型的系统。使用Hive时，将Hadoop中的数据公开为关系表，并执行SQL查询进行查询数据。基础数据可以是结构化的或非结构化的。 

在封面下，Hive将这些SQL查询转换为map / reduce作业并将它们提交给Hadoop集群。使用Hive可以编写SQL而不是Java map reduce，且允许在更高级别的抽象中工作。 

驱动程序处理解析，优化，编译和执行。Hive不会为MapReduce生成Java代码。Hive使用由定义的作业执行驱动的Map和Reduce模块（如解释器）。Hive和YARN资源管理器通信一起启动MapReduce作业。 

将Hive查询转换为MapReduce程序后，Hadoop可以使用并行处理和分布式数据库，使用高度可扩展且高度可用的Hadoop基础架构生成结果。

# Hive Data Hierarchical Structures

- Databases:在Hive中， 数据库是分隔表和数据结构的命名空间。 默认数
据库目录由hive.metastore.warehouse.dir参数定义。 每个数据库定义一个
目录。 通过指定路径来覆盖默认位置。 可以将注释和其他属性添加到
数据库定义中。 USE命令用于定义当前数据库。 以下所有命令都将在
当前数据库中的对象上执行。 可以使用ALTER DATABASE命令修改数
据库属性。
- Tables: 模式对象（将关系定义映射到基础数据的抽象表定义）
- Partitions:将表数据物理地分离为单独的数据单元。
- Buckets (or Clusters): 可以基于表的某些列的散列函数对每个分区中的
数据进行子分区。

# Hive Tables

存储在HDFS中的数据是模式读取的，这意味着Hive在写入时不会控制数据的完整性。对于Hive Managed tables，表名是Hive将分配给HDFS目录的名称。对于外部表，文件可以位于HDFS中的任何文件夹中。 

如果删除外部表，它将把数据保留在其定义的目录中。使用Hive Managed tables，如果删除表，则删除数据。 

多个模式可以连接到单个目录。

# 定义Hive-Managed Table

在HDFS中Hive表允许在非结构化数据中添加结构。使用CREATE TABLE命令定义Hive表，类似于在SQL中创建表。 
例如，以下HiveQL创建一个名为customer的新Hive-manged table：
 
CREATE TABLE customer ( customerID INT, firstName STRING, lastName STRING, birthday TIMESTAMP,
) ROW FORMAT DELIMITED FIELDS TERMINATED BY ',';
 
customer table有四列
 
ROW FORMAT可以是 DELIMITED也可以是 SERDE.
 
Hive支持以下数据类型：TINYINT、SMALLINT、INT、BIGINT、BOOLEAN、FLOAT、DOUBLE、STRING、BINARY、TIMESTAMP、VARCHAR 和DATE。
 
Hive还有四种复杂的数据类型：ARRAY, MAP, STRUCT 和 UNIONTYPE

# 定义外部表

以下CREATE语句创建名为salaries的外部表：
 
CREATE EXTERNAL TABLE salaries (gender string, age int, salary double, zip int)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ',';
 
外部表类似Hive-manged表，除了当表被删除时，Hive不会删除底层的/ apps / hive / warehouse / salaries文件夹。 

# 定义 Table LOCATION

Hive无需将基础数据存储在/ apps / hive / warehouse中。相反，通过定义LOCATION子句，可以将Hive表的文件存储在HDFS中的任何位置的文件夹中。
例如:
 
CREATE EXTERNAL TABLE salaries (gender string, age int, salary double, zip int)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ','
LOCATION '/user/train/salaries/';
 
在上表中，工资的表格数据在/ user / train / salaries目录下。

## 数据加载到Hive

Hive表的数据驻留在HDFS中。使用LOAD DATA命令将数据与表关联。虽然数据实际上并没有“加载”到任何东西，但数据确实被移动： 

对于Hive-managed tables，数据将移动到特殊的Hive子文件夹中
/apps/hive/warehouse.
 
对于外部表，数据将移动到LOCATION指定的文件夹表的定义中的子句。 

LOAD DATA命令可以从本地文件系统（使用LOCAL限定符）或已经在HDFS中的文件进行加载文件。例如，以下命令将本地文件加载到名为customers的表中： 
LOAD DATA LOCAL INPATH '/tmp/customers.csv' OVERWRITE INTO TABLE customers;

OVERWRITE选项删除表中的所有现有数据，并替换为新数据。如果要将数据附加到表的现有内容，只需省略OVERWRITE关键字即可。

如果数据已经在HDFS中，那么请不要使用LOCAL关键字：
 
LOAD DATA INPATH '/user/train/customers.csv' OVERWRITE INTO TABLE customers;
 
在上面的任何一种情况下，文件customers.csv可能会移动到HDFS下的apps / hive / warehouse的子文件夹或table’s LOCATION文件夹，同时
customers.csv的内容会与customers table相关联。
 
你还可以将数据插入到Hive表中，该表是查询的结果，这是Hive中的常用的方法。语法示例如下：
 
INSERT INTO birthdays SELECT firstName, lastName, birthday FROM customers WHERE birthday IS NOT NULL;
 
birthdays表将包含生日列不为null的所有客户

## 运行SQL查询

SELECT * FROM customers;
用WHERE clause选择列表中的行:
FROM customers SELECT firstName, lastName, address, zip WHERE
orderID > 0 GROUP BY zip;

## 使用Hive 的优点是可以用SQL:

SELECT customers.*, orders.* FROM customers JOIN orders ON
(customers.customerID = orders.customerID);
outer join, 用 OUTER 关键字：

SELECT customers.*, orders.* FROM customers LEFT OUTER JOIN orders ON
(customers.customerID = orders.customerID);

在上面的SELECT中， 将为每个客户返回一行， 包括那些没有任何订单的客户。