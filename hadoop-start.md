# 下载并安装Oracle Virtualbox

[https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)

从Google Drive下载并共享CentOS VM，其中包含Hadoop，Hive，Spark，Mysql设置和配置:

https://drive.google.com/drive/folders/1-Xc-f-VUwvq5nwMNo7SmLgvCdbAgDxvF

我们将演示如何在课堂上进行设置.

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
