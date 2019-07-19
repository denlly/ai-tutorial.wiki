# 下载Virtualbox

https://drive.google.com/open?id=10FqL0Ny_nD-XYggPZB4hUySFXYbp5dxo

# Virtaulbox 网络设置

在关闭情况下设置 VM 虚机，将网络设置 从桥接模式改为NAT模式（）

## 一、要启动与VM的putty / ssh连接，需要设置端口转发，请参见下图：

![image](https://user-images.githubusercontent.com/16236428/61179180-3c310f80-a630-11e9-9eb3-88f91635b417.png)

☞操作步骤，参考上图
* 第0步：从设置中选择网络
* 第1步：将网络适配器将桥接适配器更改为NAT
* 第2步：单击Advanced
* 第3步：单击Port Forwarding
* 第4步：在Port Forwarding弹出窗口中，单击添加（+）图标
* 第5步：输入端口转发规则：

![image](https://user-images.githubusercontent.com/16236428/61455400-fceb2180-a995-11e9-9e2e-3fe42833d347.png)

注意：端口22是ssh守护程序（服务器）在guest VM上侦听的端口
* 第6步： 单击“ok”关闭端口转发窗口
* 第7步： 在父网络窗口中单击ok

## 二、启动VM，等到它启动（几分钟后）：

![image](https://user-images.githubusercontent.com/16236428/61179201-b6fa2a80-a630-11e9-8887-0749c86ccf52.png)

## 三、在主机上启动putty或ssh

连接到localhost，但指定端口30，然后单击“打开”

![image](https://user-images.githubusercontent.com/16236428/61179216-ea3cb980-a630-11e9-85fc-e782f5e0c065.png)

## 四、你已经连上VM

![image](https://user-images.githubusercontent.com/16236428/61179222-04769780-a631-11e9-89d5-2a6b46e6307f.png)

# 配置hadoop 修改虚机下的3个文件

成为root（admin）user：

```
sudo –i
输入 password (123456)
vi /etc/hosts

127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
10.0.2.15   master master.hadoop.lan
10.0.2.15   slave01 slave02
```

保存并退出
然后在OS提示符下输入exit，保留root user＃

```
vi /opt/hadoop/etc/hadoop/slaves
#localhost
10.0.2.15   master master.hadoop.lan
```

```
vi /opt/hadoop/etc/hadoop/hdfs-site.xml

<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<!--
  Licensed under the Apache License, Version 2.0 (the "License");
  you may not use this file except in compliance with the License.
  You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0



  Unless required by applicable law or agreed to in writing, software
  distributed under the License is distributed on an "AS IS" BASIS,
  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
  See the License for the specific language governing permissions and
  limitations under the License. See accompanying LICENSE file.
-->

<!-- Put site-specific property overrides in this file. -->

<configuration>
<property>
<name>dfs.data.dir</name>
<value>file:///home/hadoop/hdfs/datanode</value>
</property>
<property>
<name>dfs.name.dir</name>
<value>file:///home/hadoop/hdfs/namenode</value>
</property>
<property>
<name>dfs.namenode.handler.count</name>
<value>160</value>
</property>
<property>
<name>dfs.datanode.address</name>
<value>10.0.2.15:55555</value>
</property>
</configuration>
```

# 练习：

假设你已经完成了最后一次home：
能够使用putty登录VM
在家庭作业doc下更新了以下3个文件和正确的IP地址：

``` shell
/etc/hosts
/opt/hadoop/etc/hadoop/slaves
/opt/hadoop/etc/hadoop/hdfs_site.xml
```

如果上述操作未完成，请先完成，否则将无法继续操作下一步。

完成以下工作，要小心操作：
1.清理并清除一些磁盘空间
```
cd /opt/hadoop
ls *.gz
如果有，请操作如下：
rm /opt/hadoop/*.gz
ls *.rpm
rm /opt/hadoop/*.rpm
sudo –i
输入密码
cd /tmp
rm –rf /tmp/*
exit 
```

2.启动hadoop，作为hadoop user在/ opt / hadoop中运行以下命令：

```
cd /opt/hadoop
start-dfs.sh
start-yarn.sh
```

可以使用命令jps来检查Hadoop java进程
```
jps
```

一旦hadoop启动后，可以作为hadoop user继续启动hive
```
cd /opt/hadoop/hive

nohup hive --service metastore &
```
需要等几分钟
可以使用命令jps进行检查，你应该能看到一个名为RunJar的进程
然后进入hive client
```
hive
```
在hive命令提示符下，可以执行类似命令：
```
show tables
```
如何退出hive client：
```
quit;
```

如何终止 hive service？
```
jps
```
使用jps显示RunJar进程id并终止该进程
```
Kill -9 <RunJar process id (some numbers)>
```
如何终止hadoop？
```
stop-dfs.sh
stop-yarn.sh
```
# 下载并安装winscp
下载地址：https://winscp.net/eng/index.php
有时你需要将文件从PC端复制到Linux VM，但是得用winscp才能复制文件
安装后，就可以启动winscp

![image](https://user-images.githubusercontent.com/16236428/61179296-54a22980-a632-11e9-8e5a-90b12bb174f0.png)

在Host name中输入localhost，在Port number输入30，在User name中输入hadoop，在Password中输入123456
然后单击login，第一次它会要求你确认，只需单击yes
然后你就可以将文件从左侧（PC侧）拖动到右侧（Linux侧）或反向拖动

![image](https://user-images.githubusercontent.com/16236428/61179301-5f5cbe80-a632-11e9-96a1-d9a2c18e6b1a.png)


## 实战心得

整个步骤都不是很复杂，就是时间有点纠结。下载还好，关键是运行 __start-all.sh__ 时候经常会出现莫名其妙的错误，安静下来。毕竟我也不是一地个吃螃蟹的人，总结下来就是两点
- 硬盘要 __大__ 因为hadoop本身就是一个吃硬盘的软件，需要有足够的硬盘空间。否则会进入安全模式，类似如下

```
The number of live datanodes 3 has reached the minimum number 0.
Safe mode will be turned off automatically once the thresholds have been reached.
Caused by: org.apache.hadoop.hdfs.server.namenode.SafeModeException: Log not rolled.
 Name node is in safe mode.
The reported blocks 632758 needs additional 5114 blocks to reach the threshold 0.9990
of total blocks 638510.
The number of live datanodes 3 has reached the minimum number 0.
Safe mode will be turned off automatically once the thresholds have been reached.
at org.apache.hadoop.hdfs.server.namenode.FSNamesystem.checkNameNodeSafeMode
```
原因就是 由于系统断电，内存不足，硬盘不足(我应该是这个原因)等原因 导致dataNode丢失超过设置的丢失百分比，系统自动进入安全模式
解决办法
- 步骤 1     执行命令退出安全模式：
  > hadoop dfsadmin -safemode leave
- 步骤 2     执行健康检查，删除损坏掉的block。
  > hdfs fsck  /  -delete
注意: 这种方式会出现数据丢失，损坏的block会被删掉

最终 启动hadoop 和 hive 后结果是这样的就大功告成了✈✈✈ 

![image](https://user-images.githubusercontent.com/16236428/61505860-d919f100-aa12-11e9-978f-3e5b0ae219c4.png)

