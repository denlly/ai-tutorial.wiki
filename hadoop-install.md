# 第一步： 在CentOS 7上安装java

1. 在安装java之前， 先用 root或具有 root 权限的用户使用以下命令设置计算
机主机名。

> # hostnamectl set-hostname master
> # vi /etc/hosts

![image](https://user-images.githubusercontent.com/16236428/61180529-5972d780-a64a-11e9-8697-d98b3c56ea18.png)

<IP 地址> master.hadoop.lan
例如:
192.168.1.41 master.hadoop.lan

![image](https://user-images.githubusercontent.com/16236428/61180539-7c9d8700-a64a-11e9-9fde-b37b3242306f.png)

2. 转到 Oracle Java download ， 按照 "curl" 命令下载系统上的最新版
本 Java SE Development Kit 8 。
# curl -LO -H "Cookie: oraclelicense=accept-securebackup-cookie"
http://download.oracle.com/otn-pub/java/jdk/8u171-
b11/512cd62ec5174c3487ac17c61aaa89e8/jdk-8u171-linux-x64.rpm
3. 当Java binary下载完毕， 根据下面的命令行安装package
# rpm -Uvh jdk-8u171-linux-x64.rpm

![image](https://user-images.githubusercontent.com/16236428/61180546-90e18400-a64a-11e9-85bb-e3e800b5b444.png)

# 第二步： 在CentOS 7安装Hadoop框架

4. 接下来， 在没有root权限的系统上创建一个新用户帐户， 用于
Hadoop 的安装路径和工作环境。 新的帐户主目录将驻留在/opt/hadoop
目录中
# useradd -d /opt/hadoop hadoop
# passwd hadoop
5. 下一步， 访问 Apache Hadoop 页面拿到最新稳定版本的链接， 下载
并存档到系统中。
# curl -O http://apache.javapipe.com/hadoop/common/hadoop-2.7.6/hadoop-
2.7.6.tar.gz
76. 解压存档将目录内容复制到 hadoop 帐户主路径。 另外， 一定要相应地
更改复制的文件权限。

> # tar xfz hadoop-2.7.6.tar.gz
> # cp -rf hadoop-2.7.6/* /opt/hadoop/
> # chown -R hadoop:hadoop /opt/hadoop/

![image](https://user-images.githubusercontent.com/16236428/61180577-f0d82a80-a64a-11e9-9d8d-208a2abd9b6a.png)

7.使用 hadoop user登录， 通过编辑. bash_profile 文件在
系统上配置 hadoop 和 Java Environment 。

> # su - hadoop
> $ vi .bash_profile

在文件末尾添加以下行:
```
## JAVA env variables export JAVA_HOME=/usr/java/default export
PATH=$PATH:$JAVA_HOME/bin export
CLASSPATH=.:$JAVA_HOME/jre/lib:$JAVA_HOME/lib:$JAVA_HOME/lib/to
ols.jar
## HADOOP env variables
export HADOOP_HOME=/opt/hadoop export
HADOOP_COMMON_HOME=$HADOOP_HOME export
HADOOP_HDFS_HOME=$HADOOP_HOME export
HADOOP_MAPRED_HOME=$HADOOP_HOME export
HADOOP_YARN_HOME=$HADOOP_HOME
export HADOOP_OPTS="-Djava.library.path=$HADOOP_HOME/lib/native"
export
HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_HOME/lib/native
export PATH=$PATH:$HADOOP_HOME/sbin:$HADOOP_HOME/bin 
```

8. 现在， 初始化环境变量， 通过以下命令检查状态：

```
$ source .bash_profile
$ echo $HADOOP_HOME
$ echo $JAVA_HOME
```
9.最后， 运行以下命令行， 用hadoop 帐户认证来配置 ssh key（
相应地使用ssh-copy-id命令替换主机名或FQDN）
此外， 给密码留空， 便于通过ssh自动登录。
$ ssh-keygen -t rsa
$ ssh-copy-id master.hadoop.lan

![image](https://user-images.githubusercontent.com/16236428/61180587-414f8800-a64b-11e9-9a3b-b6dcd3503147.png)

# 第三步： 在 CentOS 7 中配置 Hadoop
10. 现在， 在 pseudo distributed mode下， 可以对单个节点通过编辑其配置
文件来设置 Hadoop cluster。

hadoop 配置文件的位置在 $HADOOP_HOME/etc/hadoop/， 在本教程中由
hadoop帐户主目录（/ opt / hadoop /） 路径表示。 hadoop用户 登录后， 就
可以开始编辑以下配置文件。

首先要编辑core-site.xml文件。 此文件包含有关Hadoop实例使用的端口号，
文件系统分配的内存， 数据存储内存限制以及Read/Write缓冲区大小的信
息。

$ vi etc/hadoop/core-site.xml

在<configuration> ... </ configuration>标签之间添加以下属性。 对hadoop实
例使用localhost或自己的计算机FQDN。
```
<property>
<name>fs.defaultFS</name>
<value>hdfs://master.Hadoop.lan:9000/</value>
</property> 
```

11. 接下来打开、 编辑hdfs-site.xml文件。 该文件包含有关本地文件系统的
复制数据、 namenode 路径和 datanode 路径的值的信息。

> $ vi etc/hadoop/hdfs-site.xml

在<configuration>...</configuration>标签之间添加以下属性。
在本指南中， 我们使用/opt/volume/ directory 存储我们的 hadoop 文件系统。
相应地替换 dfs.data.dir 和 dfs.name.dir 值。

```
<property>
<name>dfs.data.dir</name>
<value>file:///opt/volume/datanode</value>
</property>
<property>
<name>dfs.name.dir</name>
<value>file:///opt/volume/namenode</value>
</property>
```

12. 因为已指定 /op/volume/ 作为我们的hadoop 文件系统存储， 所以我们需
要从root帐户创建这两个目录（datanode和namenode） ， 并执行以下命令
将所有权限授予hadoop帐户。
```
$ su root
# mkdir -p /opt/volume/namenode
# mkdir -p /opt/volume/datanode
# chown -R hadoop:hadoop /opt/volume/
# ls -al /opt/ #Verify permissions
# exit
#Exit root account to turn back to hadoop user
```

13. 接下来， 创建mapred-site.xml 文件以指定我们在使用 yarn MapReduce框架
> $ vi etc/hadoop/mapred-site.xml
将以下摘录添加到mapred-site.xml 文件：
```
<?xml version="1.0"?> <?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<configuration>
<property>
<name>mapreduce.framework.name</name>
<value>yarn</value>
</property>
</configuration>
```

14. 现在， 在<configuration> ... </ configuration>标签之间
使用以下语句编辑yarn-site.xml文件：

> $ vi etc/hadoop/yarn-site.xml

将以下摘录添加到yarn-site.xml文件中:

```
<property>
<name>yarn.nodemanager.aux-services</name>
<value>mapreduce_shuffle</value>
</property>
```

![image](https://user-images.githubusercontent.com/16236428/61180607-b15e0e00-a64b-11e9-9b9a-3efde35161f2.png)

15. 最后， 在hadoop-env.sh 文件中编辑以下行， 为Hadoop environment 设置
Java home变量。

> $ vi etc/hadoop/hadoop-env.sh

编辑下面的行指向你的 Java 系统路径。

> export JAVA_HOME=/usr/java/default/

16. 另外， 将slave文件中的localhost值替换为指向本教程开头设置的计算机
主机名。
> $ vi etc/hadoop/slaves

17. 一旦设置了hadoop单节点集群， 就可以通过使用以下命令来格式化 /
opt / volume / namenode存储目录进而初始化HDFS文件系统：
> $ hdfs namenode -format

![image](https://user-images.githubusercontent.com/16236428/61180632-0a2da680-a64c-11e9-86f7-3c878ed4b817.png)


# 第五步： 启动、 测试Hadoop Cluster
18. Hadoop 命令位于 $HADOOP _home/sbin 目录中。 如要启动 Hadoop
services， 请在控制台运行以下命令：
$ start-dfs.sh
$ start-yarn.sh
使用以下命令检查服务状态。
$ jps

![image](https://user-images.githubusercontent.com/16236428/61180645-3812eb00-a64c-11e9-8774-448fdd6622e1.png)

19. 测试hadoop文件系统集群， 需要在HDFS文件系统中创建一个随机目
录， 并将文件从本地文件系统复制到HDFS存储（将数据插入HDFS） 。
> $ hdfs dfs -mkdir /my_storage
> $ hdfs dfs -put LICENSE.txt /my_storage
查看文件内容或列出HDFS文件系统内的目录， 需运行以下命令：
> $ hdfs dfs -cat /my_storage/LICENSE.txt
> $ hdfs dfs -ls /my_storage/
检索从HDFS到本地文件系统的数据， 运行以下命令：
> $ hdfs dfs -get /my_storage/ ./
运行以下命令获取HDFS命令选项的完整列表：
> $ hdfs dfs -help
# 第六步： 浏览 Hadoop Services
20. 从远程浏览器访问 Hadoop 服务， 需要访问以下链接(相应地替换 FQDN
的 IP 地址)。 此外， 必须确保以下端口在系统防火墙处于打开状态。
关于 NameNode service的Hadoop概述
http://192.168.1.41:50070

![image](https://user-images.githubusercontent.com/16236428/61180660-76a8a580-a64c-11e9-8d32-2fe788708b2c.png)

用于Hadoop 文件系统浏览 (目录浏览)
http://192.168.1.41:50070/explorer.html
![image](https://user-images.githubusercontent.com/16236428/61180687-b7a0ba00-a64c-11e9-8b82-27803dd1b999.png)

![image](https://user-images.githubusercontent.com/16236428/61180696-d30bc500-a64c-11e9-8f57-cadd73909d37.png)


![image](https://user-images.githubusercontent.com/16236428/61180702-eb7bdf80-a64c-11e9-9b47-1c2dfe5f3a20.png)

# 第七步： 管理 Hadoop Services
21. 停止所有 hadoop 实例， 运行以下命令:
> $ stop-yarn.sh
> $ stop-dfs.sh

22.为了启用Hadoop daemons system-wide， 要使用root用户登录， 打开
/etc/rc.local文件进行编辑并添加以下行：
> $ su - root # vi /etc/rc.local

将这些摘录添加到 rc.local文件中。

su - hadoop -c "/opt/hadoop/sbin/start-dfs.sh"
su - hadoop -c "/opt/hadoop/sbin/start-yarn.sh"
exit 0

然后， 为rc.local文件添加可执行权限， 并通过运行以下命令启动和检查
服务状态：
```
$ chmod +x /etc/rc.d/rc.local
$ systemctl enable rc-local
$ systemctl start rc-local
$ systemctl status rc-local
```
就是这样！ 下次重启时， Hadoop services将自动启动!你需
要做的就是启动一个兼容Hadoop的应用程序即可， 就可以正式
开始了