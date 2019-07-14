# 第一步 —安装Docker
官方CentOS 7存储库中提供的Docker安装包可能不是最新版本。 下载最新版本， 从
官方Docker repository安装Docker， 本节将展示具体如何做。
首先要先更新package数据库：

> sudo yum check-update

现在运行这行命令， 添加官方Docker repository， 下载 Docker的最新版本， 进行安装：

> curl -fsSL https://get.docker.com/ | sh

安装完成， 启动Docker daemon:

> sudo systemctl start docker

查看运行：

> sudo systemctl status docker

# 第二步 — 在没有 Sudo 的情况下执行docker命令 (可选)
默认情况下， 运行docker 命令需要 root 权限—即， 必须在命令前面加上前缀
sudo。 它还可以由docker组中的用户运行， 在安装docker时会自动创建。 如果尝试
运行docker命令， 而不将其与 sudo 加前缀或不在docker组中， 你会得到如下的输
出:

如果您想在运行docker命令时避免键入sudo， 请将您的用户名添加到docker组：
sudo usermod -aG docker $(whoami)

退出， 再登录。

如果要加新用户：
sudo usermod -aG docker username

新用户也要退出， 再登录。
查看有没有DOCKER集装箱在运行：

```
-bash-4.2$ docker ps
CONTAINER ID IMAGE COMMAND CREATED
STATUS PORTS NAMES
-bash-4.2$
```
现在你已经安装了Docker， 接着安装 Docker Compose。
首要条件是安装python-pip：
```
sudo yum install epel-release
sudo yum install -y python-pip
```
接下来你可以安装Docker Compose：
```
sudo pip install docker-compose
```
你还需要升级 CentOS 7 上的Python packages， 拿到 docker-compose 后才
可以正常运行:
```
sudo yum upgrade python*
```

# 用Docker Compose运行 container：

公共Docker注册表Docker Hub包含一个简单的Hello World图像。 现在我
们已经安装了Docker Compose， 接下来用这个非常简单的例子来测试它。
首先为YAML文件创建一个目录：

> mkdir hello-world

变成目录

> cd hello-world

现在创建 YAML file。 你可用最熟悉的遍的text editor：

>nano docker-compose.yml

将以下内容放入文件， 保存文件， 然后退出文本编辑器：
```
docker-compose.yml
my-test:
image: hello-world

-bash-4.2$ docker-compose up
Pulling my-test (hello-world:)...
latest: Pulling from library/hello-world
d1725b59e92d: Pull complete
Digest: sha256:0add3ace90ecb4adbf7777e9aacf18357296e799f81cabc9fde470971e499788
Status: Downloaded newer image for hello-world:latest
Creating hello-world_my-test_1 ... done
Attaching to hello-world_my-test_1
my-test_1 |
my-test_1 | Hello from Docker!
my-test_1 | This message shows that your installation appears to be working correctly.
my-test_1 |
my-test_1 | To generate this message, Docker took the following steps:
my-test_1 | 1. The Docker client contacted the Docker daemon.
my-test_1 | 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
my-test_1 | (amd64)
my-test_1 | 3. The Docker daemon created a new container from that image which runs the
my-test_1 | executable that produces the output you are currently reading.
my-test_1 | 4. The Docker daemon streamed that output to the Docker client, which sent it
my-test_1 | to your terminal.
my-test_1 |
my-test_1 | To try something more ambitious, you can run an Ubuntu container with:
my-test_1 | $ docker run -it ubuntu bash
my-test_1 |
my-test_1 | Share images, automate workflows, and more with a free Docker ID:
my-test_1 | https://hub.docker.com/
my-test_1 |
my-test_1 | For more examples and ideas, visit:
my-test_1 | https://docs.docker.com/get-started/
my-test_1 |
hello-world_my-test_1 exited with code 0
-bash-4.2$
```

# Using Docker for Hadoop

用 docker-compose 来使用docker 集装箱
检查docker container运行状态：
docker ps
停止docker container：
docker stop <container id>
启动， 在home目录中创建文件夹：
mkdir ~/docker
cd ~/docker

# Docker – Hadoop

从github下载Hadoop
git clone https://github.com/big-data-europe/docker-hadoop.git
以上命令用于建一个叫docker-hadoop的文件夹
第一步要建docker container
cd docker-hadoop
docker-compose up
由于docker图像要从 internet 下载， 所以会花些时间， 但是启动是很快
的第二步： 运行docker-compose， (请注意， 你需要在有
docker-compose.yml file目录中运行 )， 可以按以下命令查看docker comtainer：
然后运行docker-compose
[gjen@localhost docker-hadoop]$ docker ps
CONTAINER ID IMAGE COMMAND CREATED
STATUS PORTS NAMES
35d0c2cbaa60 bde2020/hive:2.3.2-postgresql-metastore "entrypoint.sh /bin/…" 3 days
ago Up About a minute 0.0.0.0:10000->10000/tcp, 10002/tcp dockerhive_hive-server_1
f6968b39d719 bde2020/hadoop-namenode:2.0.0-hadoop2.7.4-java8 "/entrypoint.sh /run…"
3 days ago Up About a minute (healthy) 0.0.0.0:50070->50070/tcp dockerhive_namenode_1
17878fa8d061 shawnzhu/prestodb:0.181 "./bin/launcher run" 3 days ago
Up About a minute 0.0.0.0:8080->8080/tcp docker-hive_prestocoordinator_1
63bf46860496 bde2020/hive-metastore-postgresql:2.3.0 "/docker-entrypoint.…" 3
days ago Up About a minute 5432/tcp docker-hive_hivemetastore-postgresql_1
97c73779ee9d bde2020/hadoop-datanode:2.0.0-hadoop2.7.4-java8 "/entrypoint.sh /run…"
3 days ago Up About a minute (healthy) 0.0.0.0:50075->50075/tcp dockerhive_datanode_1
c9ba85362e3a bde2020/hive:2.3.2-postgresql-metastore "entrypoint.sh /opt/…" 3 days
ago Up About a minute 10000/tcp, 0.0.0.0:9083->9083/tcp, 10002/tcp dockerhive_hive-metastore_1
[gjen@localhost docker-hadoop]$

# 浏览以下Hadoop nodes

* * Namenode: http://<dockerhadoop_IP_address>:50070/dfshealth.html#tab-overview
* * History server: http://<dockerhadoop_IP_address>:8188/applicationhistory
* * Datanode: http://<dockerhadoop_IP_address>:50075/
* * Nodemanager: http://<dockerhadoop_IP_address>:8042/node
* * Resource manager: http://<dockerhadoop_IP_address>:8088/

例子：
(10.0.0.38 是运行docker的服务器） ：
http://10.0.0.38:50070/dfshealth.html#tab-overview
Name Node:

![image](https://user-images.githubusercontent.com/16236428/61180288-e4ea6980-a646-11e9-813a-4e929425059e.png)

Data node:
http://10.0.0.38:50075/

![image](https://user-images.githubusercontent.com/16236428/61180307-f6cc0c80-a646-11e9-9919-c33d36a98206.png)


# 如何进入 docker container?
列出docker container：
```
> docker ps
[gjen@localhost docker-hadoop]$ docker ps
CONTAINER ID IMAGE COMMAND CREATED STATUS PORTS NAMES
35d0c2cbaa60 bde2020/hive:2.3.2-postgresql-metastore "entrypoint.sh /bin/…" 3 days ago Up 36 minutes 0.0.0.0:10000-
>10000/tcp, 10002/tcp docker-hive_hive-server_1
f6968b39d719 bde2020/hadoop-namenode:2.0.0-hadoop2.7.4-java8 "/entrypoint.sh /run…" 3 days ago Up 36 minutes (healthy)
0.0.0.0:50070->50070/tcp docker-hive_namenode_1
17878fa8d061 shawnzhu/prestodb:0.181 "./bin/launcher run" 3 days ago Up 36 minutes 0.0.0.0:8080->8080/tcp
docker-hive_presto-coordinator_1
63bf46860496 bde2020/hive-metastore-postgresql:2.3.0 "/docker-entrypoint.…" 3 days ago Up 36 minutes 5432/tcp
docker-hive_hive-metastore-postgresql_1
97c73779ee9d bde2020/hadoop-datanode:2.0.0-hadoop2.7.4-java8 "/entrypoint.sh /run…" 3 days ago Up 36 minutes (healthy)
0.0.0.0:50075->50075/tcp docker-hive_datanode_1
c9ba85362e3a bde2020/hive:2.3.2-postgresql-metastore "entrypoint.sh /opt/…" 3 days ago Up 36 minutes 10000/tcp,
0.0.0.0:9083->9083/tcp, 10002/tcp docker-hive_hive-metastore_1
[gjen@localhost docker-hadoop]$ docker ps
CONTAINER ID IMAGE COMMAND CREATED STATUS PORTS NAMES
35d0c2cbaa60 bde2020/hive:2.3.2-postgresql-metastore "entrypoint.sh /bin/…" 3 days ago Up 42 minutes 0.0.0.0:10000-
>10000/tcp, 10002/tcp docker-hive_hive-server_1
f6968b39d719 bde2020/hadoop-namenode:2.0.0-hadoop2.7.4-java8 "/entrypoint.sh /run…" 3 days ago Up 42 minutes (healthy)
0.0.0.0:50070->50070/tcp docker-hive_namenode_1
17878fa8d061 shawnzhu/prestodb:0.181 "./bin/launcher run" 3 days ago Up 42 minutes 0.0.0.0:8080->8080/tcp
docker-hive_presto-coordinator_1
63bf46860496 bde2020/hive-metastore-postgresql:2.3.0 "/docker-entrypoint.…" 3 days ago Up 42 minutes 5432/tcp
docker-hive_hive-metastore-postgresql_1
97c73779ee9d bde2020/hadoop-datanode:2.0.0-hadoop2.7.4-java8 "/entrypoint.sh /run…" 3 days ago Up 42 minutes (healthy)
0.0.0.0:50075->50075/tcp docker-hive_datanode_1
c9ba85362e3a bde2020/hive:2.3.2-postgresql-metastore "entrypoint.sh /opt/…" 3 days ago Up 42 minutes 10000/tcp,
0.0.0.0:9083->9083/tcp, 10002/tcp docker-hive_hive-metastore_1
```

> docker exec -it f6968b39d719 bash

在HDFS创建文件夹 (Hadoop文件系统， 在data node上)， 命名 /my_storage
root@f6968b39d719:/# hdfs dfs -mkdir /my_storage
将文件从本地文件系统复制到HDFS /my_storage

```
root@f6968b39d719:/hadoop/dfs# echo "hello" > /tmp/x
root@f6968b39d719:/hadoop/dfs# cat /tmp/x
hello
root@f6968b39d719:/hadoop/dfs# hdfs dfs -put /tmp/x /my_storage
root@f6968b39d719:/hadoop/dfs# hdfs dfs -ls /my_storage
Found 1 items
-rw-r--r-- 3 root supergroup 6 2018-09-05 22:35 /my_storage/x94
```

## 停止所有docker containers
```
Example:
[gjen@localhost ~]$ for i in $(docker ps | grep -v "CONTAINER ID" | awk '{print $1}'); do echo $i; docker stop $i; done
26e137126e86
26e137126e86
33647766d692
33647766d692
347967329c71
347967329c71
35d0c2cbaa60
35d0c2cbaa60
f6968b39d719
f6968b39d719
17878fa8d061
17878fa8d061
63bf46860496
63bf46860496
97c73779ee9d
97c73779ee9d
c9ba85362e3a
c9ba85362e3a
337d1ceadea9
337d1ceadea9
11b4ed699a01
11b4ed699a01
0e6173a49bbe
0e6173a49bbe
ad7df1951ed7
ad7df1951ed7
efef75fd1b11
efef75fd1b11
8296299f8d84
8296299f8d84
147f4e01a01e
147f4e01a01e
[gjen@localhost ~]$ docker ps
CONTAINER ID IMAGE COMMAND CREATED STATUS PORTS NAMES95

```
Docker – HIVE container（还包括 Hadoop， 意味着你不需要启动另一个
"hadoop"， 除非其他 hadoop 集群上有数据）
在github下载docker-hive
cd ~/docker
git clone https://github.com/big-data-europe/docker-hive.git

在 ~/docker/docker-hive中创建目录
> cd docker-hive
启动 docker containers （因为它要先从网上下载， 运行需要点时间）
```
[gjen@localhost docker-hive]$ docker-compose up -d
Starting docker-hive_presto-coordinator_1 ... done
Starting docker-hive_hive-server_1 ... done
Starting docker-hive_hive-metastore-postgresql_1 ... done
Starting docker-hive_hive-metastore_1 ... done
Starting docker-hive_namenode_1 ... done
Starting docker-hive_datanode_1 ... Done
[gjen@localhost docker-hive]$ docker ps
CONTAINER ID IMAGE COMMAND CREATED STATUS
PORTS NAMES
35d0c2cbaa60 bde2020/hive:2.3.2-postgresql-metastore "entrypoint.sh /bin/…" 3 days ago Up 4
seconds 0.0.0.0:10000->10000/tcp, 10002/tcp docker-hive_hive-server_1
f6968b39d719 bde2020/hadoop-namenode:2.0.0-hadoop2.7.4-java8 "/entrypoint.sh /run…" 3 days ago
Up 3 seconds (health: starting) 0.0.0.0:50070->50070/tcp docker-hive_namenode_1
17878fa8d061 shawnzhu/prestodb:0.181 "./bin/launcher run" 3 days ago Up 4 seconds
0.0.0.0:8080->8080/tcp docker-hive_presto-coordinator_1
63bf46860496 bde2020/hive-metastore-postgresql:2.3.0 "/docker-entrypoint.…" 3 days ago Up 4
seconds 5432/tcp docker-hive_hive-metastore-postgresql_1
97c73779ee9d bde2020/hadoop-datanode:2.0.0-hadoop2.7.4-java8 "/entrypoint.sh /run…" 3 days ago
Up 3 seconds (health: starting) 0.0.0.0:50075->50075/tcp docker-hive_datanode_1
c9ba85362e3a bde2020/hive:2.3.2-postgresql-metastore "entrypoint.sh /opt/…" 3 days ago Up 3
seconds 10000/tcp, 0.0.0.0:9083->9083/tcp, 10002/tcp docker-hive_hive-metastore_1
```

## 将数据加载到Hive

进入docker container：

```
[gjen@localhost docker-hive]$ docker-compose exec hive-server bash
root@35d0c2cbaa60:/opt# hive
SLF4J: Class path contains multiple SLF4J bindings.
SLF4J: Found binding in [jar:file:/opt/hive/lib/log4j-slf4j-impl-
2.6.2.jar!/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: Found binding in [jar:file:/opt/hadoop-2.7.4/share/hadoop/common/lib/slf4jlog4j12-1.7.10.jar!/org/slf4j/impl/StaticLoggerBinder.class]
SLF4J: See http://www.slf4j.org/codes.html#multiple_bindings for an explanation.
SLF4J: Actual binding is of type [org.apache.logging.slf4j.Log4jLoggerFactory]
Logging initialized using configuration in file:/opt/hive/conf/hive-log4j2.properties
Async: true
Hive-on-MR is deprecated in Hive 2 and may not be available in the future versions.
Consider using a different execution engine (i.e. spark, tez) or using Hive 1.X releases.
hive>
> CREATE TABLE pokes (foo INT, bar STRING);
> LOAD DATA LOCAL INPATH '/opt/hive/examples/files/kv1.txt' OVERWRITE INTO
TABLE pokes;
quit;

```

## Get prestoDB

PrestoDB是开放资源， 由Facebook开发
docker container退出：
```

wget https://repo1.maven.org/maven2/com/facebook/presto/presto-cli/0.183/presto-cli-0.183-
executable.jar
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
(10 rows)99
```
## Docker – Spark

要让Hive和Hadoop运行， 在 docker-hive直接启动他们就ok
使用 [docker-compose](http://docs.docker.com/compose)创建简单的独立集群：
docker-compose up100

```
[gjen@localhost docker-hive]$ docker ps
CONTAINER ID IMAGE COMMAND CREATED STATUS
PORTS NAMES
33647766d692 gettyimages/spark "bin/spark-class org…" 4 days ago Up 3
hours 7012-7015/tcp, 8881/tcp, 0.0.0.0:8081->8081/tcp
docker-spark_worker_1
347967329c71 gettyimages/spark "bin/spark-class org…" 4 days ago Up 3 hours
0.0.0.0:4040->4040/tcp, 0.0.0.0:6066->6066/tcp, 0.0.0.0:7077->7077/tcp, 0.0.0.0:8181->8181/tcp, 7001-
7005/tcp docker-spark_master_1
35d0c2cbaa60 bde2020/hive:2.3.2-postgresql-metastore "entrypoint.sh /bin/…" 5 days ago Up
5 seconds 0.0.0.0:10000->10000/tcp, 10002/tcp
docker-hive_hive-server_1
f6968b39d719 bde2020/hadoop-namenode:2.0.0-hadoop2.7.4-java8 "/entrypoint.sh /run…" 5 days ago
Up 5 seconds (health: starting) 0.0.0.0:50070->50070/tcp
docker-hive_namenode_1
17878fa8d061 shawnzhu/prestodb:0.181 "./bin/launcher run" 5 days ago Up 5
seconds 0.0.0.0:8080->8080/tcp dockerhive_presto-coordinator_1
63bf46860496 bde2020/hive-metastore-postgresql:2.3.0 "/docker-entrypoint.…" 5 days ago
Up 5 seconds 5432/tcp dockerhive_hive-metastore-postgresql_1
97c73779ee9d bde2020/hadoop-datanode:2.0.0-hadoop2.7.4-java8 "/entrypoint.sh /run…" 5 days ago
Up 5 seconds (health: starting) 0.0.0.0:50075->50075/tcp
docker-hive_datanode_1
c9ba85362e3a bde2020/hive:2.3.2-postgresql-metastore "entrypoint.sh /opt/…" 5 days ago Up
5 seconds 10000/tcp, 0.0.0.0:9083->9083/tcp, 10002/tcp
docker-hive_hive-metastore_1
[gjen@localhost docker-hive]$
```

# 案例研究1房地产：

由于行业， 房地产活动概述为与收购， 出售， 所有者经营或租赁物业
相关的任何经济交易。 此外， 还包括创收住宅物业， 如公寓， 建筑物和
单间房租。

房地产服务并未包含在该行业内。 此外， 房地产服务样本包括经纪
人， 物业管理， 评估师， 投资物业分析师和不同的顾问。
所有使用大数据的分析师都在使用Hive或其他工具来查询数据集并轻松
获得结果。 虽然存在其他查询语言， 但与传统方法相比， Hive为我们提
供了各种新功能。

因此， 根据房地产领域加速消费者的需求， 过滤了一系列信息并将
其移交给数据分析师团队。

给定要执行分析的数据集， 请回答以下来自买家的最受好评的问题。
使用scp将文件从PC或Mac复制到Virtualbox上运行的CentOS VM

如果你有Mac， 你已经有了scp命令
如果您有Windows， 可以从中下载winscp https://winscp.net/eng/index.php
复制real_estate.csv（助教可以从谷歌驱动器下载它） ， 使用scp复制到CentOS
VM上的/ tmp， 我将在课堂上演示供您观看。
然后在CentOS上， 将real_estate.csv复制到运行Hive服务器的docker容器中的/ tmp
复制文件到docker或docker之外的语法是
```
docker cp --help
```

要将real_estate.csv复制到docker container id 45fab2fdc91e到其文件夹/ tmp， 请执
行以下操作：

```
docker cp /opt/hadoop/docker/use_cases/realestate/real_estate.csv 45fab2fdc91e： / tmp103
在Hive中创建一个表：
hive> create table realEstate (Street string, City string, Zip int, State string,
Beds int, Baths int, sq_feet int, flat_type string, Price int) row format delimited
Fields terminated BY ',' stored AS textfile;
OK
Time taken: 2.038 seconds
```

将数据导入表realEstate：

```
hive> load data local inpath '/tmp/real_estate.csv' into table realEstate;
Loading data to table default.realestate
OK
Time taken: 1.316 seconds104
```

查询表realEstate：

```
hive> select * from default.realestate limit 10;
OK
street city NULL state NULL NULL NULL type NULL
3526 HIGH ST SACRAMENTO 95838 CA 2 1 836 Residential NULL
51 OMAHA CT SACRAMENTO 95823 CA 3 1 1167 Residential NULL
2796 BRANCH ST SACRAMENTO 95815 CA 2 1 796 Residential NULL
2805 JANETTE WAY SACRAMENTO 95815 CA 2 1 852 Residential NULL
6001 MCMAHON DR SACRAMENTO 95824 CA 2 1 797 Residential NULL
5828 PEPPERMILL CT SACRAMENTO 95841 CA 3 1 1122 Condo NULL
6048 OGDEN NASH WAY SACRAMENTO 95842 CA 3 2 1104 Residential NULL
2561 19TH AVE SACRAMENTO 95820 CA 3 1 1177 Residential NULL
11150 TRINITY RIVER DR Unit 114 RANCHO CORDOVA 95670 CA 2 2 941 Condo NULL
Time taken: 1.427 seconds, Fetched: 10 row(s)105
```

表中的列项看起来比较奇怪， 这是因为Hive把real_estate.csv的第一列当做
数据进行处理， 但事实上， 它并非数据， 因此查询时应该忽略。
修改如下：

```
hive> alter table realEstate set tblproperties ("skip.header.line.count"="1");
OK
Time taken: 0.073 seconds106
hive> select * from default.realestate limit 10;
OK
3526 HIGH ST SACRAMENTO 95838 CA 2 1 836 Residential NULL
51 OMAHA CT SACRAMENTO 95823 CA 3 1 1167 Residential NULL
2796 BRANCH ST SACRAMENTO 95815 CA 2 1 796 Residential NULL
2805 JANETTE WAY SACRAMENTO 95815 CA 2 1 852 Residential NULL
6001 MCMAHON DR SACRAMENTO 95824 CA 2 1 797 Residential NULL
5828 PEPPERMILL CT SACRAMENTO 95841 CA 3 1 1122 Condo NULL
6048 OGDEN NASH WAY SACRAMENTO 95842 CA 3 2 1104 Residential NULL
2561 19TH AVE SACRAMENTO 95820 CA 3 1 1177 Residential NULL
11150 TRINITY RIVER DR Unit 114 RANCHO CORDOVA 95670 CA 2 2 941 Condo
NULL
7325 10TH ST RIO LINDA 95673 CA 3 2 1146 Residential NULL
Time taken: 0.143 seconds, Fetched: 10 row(s)
```

之后， 在输出中你会看到没有列标题107
如要查看表中的列， 执行下面的命令：

```
hive> describe default.realestate
> ;
OK
street string
city string
zip int
state string
beds int
baths int
sq_feet int
flat_type string
price int
Time taken: 0.043 seconds, Fetched: 9 row(s)108
```

在输出显示列标题：

```
hive> set hive.cli.print.header=true
> ;
hive> select * from default.realestate limit 10;
OK
realestate.street realestate.city realestate.zip realestate.state realestate.beds realestate.baths
realestate.sq_feetrealestate.flat_type realestate.price
3526 HIGH ST SACRAMENTO 95838 CA 2 1 836 Residential NULL
51 OMAHA CT SACRAMENTO 95823 CA 3 1 1167 Residential NULL
2796 BRANCH ST SACRAMENTO 95815 CA 2 1 796 Residential NULL
2805 JANETTE WAY SACRAMENTO 95815 CA 2 1 852 Residential NULL
6001 MCMAHON DR SACRAMENTO 95824 CA 2 1 797 Residential NULL
5828 PEPPERMILL CT SACRAMENTO 95841 CA 3 1 1122 Condo NULL
6048 OGDEN NASH WAY SACRAMENTO 95842 CA 3 2 1104 Residential NULL
2561 19TH AVE SACRAMENTO 95820 CA 3 1 1177 Residential NULL
11150 TRINITY RIVER DR Unit 114 RANCHO CORDOVA 95670 CA 2 2 941 Condo
NULL
7325 10TH ST RIO LINDA 95673 CA 3 2 1146 Residential NULL
Time taken: 0.106 seconds, Fetched: 10 row(s)
```

