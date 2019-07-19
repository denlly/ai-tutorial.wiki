# 下载并安装Oracle Virtualbox

[https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)

从Google Drive下载并共享CentOS VM，其中包含Hadoop，Hive，Spark，Mysql设置和配置:

https://drive.google.com/drive/folders/1-Xc-f-VUwvq5nwMNo7SmLgvCdbAgDxvF

我们将演示如何在课堂上进行设置.具体配置过程可以按照 [virtualbox 设置](Virtaulbox-设置) 

## 下载安装putty
Host：localhost
Port： 30

用户名： hadoop
密码：    123456

执行程序
/opt/hadoop/sbin

## 设置文件
* /opt/hadoop/etc/hadoop

capacity-scheduler.xml  
https://hadoop.apache.org/docs/r2.7.1/hadoop-yarn/hadoop-yarn-site/CapacityScheduler.html

core-site.xml 
https://hadoop.apache.org/docs/r1.2.1/cluster_setup.html 

hadoop-policy.xml  
https://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/ServiceLevelAuth.html

hdfs-site.xml 
https://hadoop.apache.org/docs/r2.8.0/hadoop-project-dist/hadoop-hdfs/hdfs-default.xml

httpfs-site.xml 
https://hadoop.apache.org/docs/r3.0.3/hadoop-hdfs-httpfs/ServerSetup.html

kms-acls.xml 
kms-site.xml  
https://hadoop.apache.org/docs/r2.8.0/hadoop-kms/index.html#StartStop_the_KMS


mapred-site.xml 
https://hadoop.apache.org/docs/r2.7.2/hadoop-mapreduce-client/hadoop-mapreduce-client-core/mapred-default.xml

yarn-site.xml
https://hadoop.apache.org/docs/r2.7.7/hadoop-yarn/hadoop-yarn-common/yarn-default.xml

## 最基本的：

core-site.xml 
https://hadoop.apache.org/docs/r2.8.0/hadoop-project-dist/hadoop-common/core-default.xml

hdfs-site.xml 
https://hadoop.apache.org/docs/r2.8.0/hadoop-project-dist/hadoop-hdfs/hdfs-default.xml

## Hdfs (hadoop 文件系统)  vs  OS文件系统:

文件系统是操作系统用于跟踪磁盘或分区上的文件的方法和数据结构;也就是说，文件在磁盘上的组织方式。该单词还用于指代用于存储文件或文件系统类型的分区或磁盘。

HDFS是一种分布式文件系统，它以分布式方式跨各种从属机器存储数据。

HDFS创建了一个资源抽象，可以将HDFS逻辑上视为用于存储大数据的单个单元，但实际上是以分布式方式将数据存储在多个节点上。在这里，有主从架构。在HDFS中，Namenode是主节点，Datanodes是从属节点。

HDFS的主要组件是NameNode和DataNode。
Hdfs 命令：
hdfs dfs -help

要测试hadoop文件系统集群，请在HDFS文件系统中创建一个随机目录，并将文件从本地文件系统复制到HDFS存储（将数据插入HDFS）。

$ hdfs dfs -mkdir / my_storage
$ hdfs dfs -put LICENSE.txt / my_storage
o查看文件内容或列出HDFS文件系统内的目录，发出以下命令：

$ hdfs dfs -cat /my_storage/LICENSE.txt
$ hdfs dfs -ls / my_storage /

通过发出以下命令获取HDFS命令选项的完整列表：

$ hdfs dfs -help


要测试hadoop文件系统集群，请在HDFS文件系统中创建一个随机目录，并将文件从本地文件系统复制到HDFS存储（将数据插入HDFS）。
```
$ hdfs dfs -mkdir / my_storage
$ hdfs dfs -put LICENSE.txt / my_storage
```

查看文件内容或列出HDFS文件系统内的目录，发出以下命令：
```
$ hdfs dfs -cat /my_storage/LICENSE.txt
$ hdfs dfs -ls / my_storage /
```
通过发出以下命令获取HDFS命令选项的完整列表：

$ hdfs dfs -help


## 参考资料

[hadoop-project-dist/hadoop-common/SingleCluster.html](https://hadoop.apache.org/docs/r2.7.1/hadoop-project-dist/hadoop-common/SingleCluster.html)