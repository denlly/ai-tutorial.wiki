Apache Spark是一个用于处理大规模数据的快速通用的计算引擎。
* Ø 速度快
* Ø 易用 ... 在 Java、 Scala、 Python、 R 和 SQL 中快速编写应用程序。
* Ø 通用 ... 结合 SQL, streaming, and 复杂的分析
* Ø 兼容性好 ... Spark 可在 Hadoop、 Apache Mesos、 Kubernetes、standalone上运行， 可单独运行， 可在cloud上运行。 可处理多种数
据

![image](https://user-images.githubusercontent.com/16236428/61179916-98e7f680-a63f-11e9-88bd-bbb3261aeb18.png)

Spark 包含了以下模块：

![image](https://user-images.githubusercontent.com/16236428/61179929-098f1300-a640-11e9-8212-a5b41e093953.png)

# 概述
在较高的层次， 每个Spark应用程序都包含一个驱动程序， 该程序运行
用户的主要功能， 并在集群上执行各种并行操作。 Spark的主要特色是弹
性分布式数据集（RDD） ， 它是跨群集节点分区的元素集合， 可以并行操
作。 RDD是通过从Hadoop文件系统（或其他Hadoop支持的文件系统） 中的
文件或驱动程序中的现有Scala集合开始并对其进行转换来创建的。 用户还
可以要求Spark在内存中保留RDD， 允许它在并行操作中有效地重用。 最后，
RDD会自动从节点故障中恢复。

Spark中的第二个特色是可以在并行操作中使用的共享变量。 默认情况
下， 当Spark并行运行一个函数作为不同节点上的一组任务时， 它会将函数
中使用的每个变量的副本发送给每个任务。 有时， 变量需要跨任务共享，
或者在任务和驱动程序之间共享。 Spark支持两种类型的共享变量： 广播变
量， 可用于缓存所有节点的内存中的值;累加器， 它们是仅“added”到的变量，
例如计数器和总和。

本指南中的Spark对支持的每种语言均体现这些功能。 如果你启动Spark
的交互式shell， 最简单的方法是使用它 - 用于Scala shell的bin / spark-shell或
用于Python的bin / pyspark。

# SPARK 单独运行系统需求：
```
Java (JRE) 7+
Python 2.6 or higher
运行 yum update
$ sudo yum update
停止机器防火墙， 或开放有关网络端口：
$ sudo systemclt stop firewall-cmd
Or
$sudo service iptables status
$sudo service iptables stop
停止 SELinux
$ sudo setenforce 0
上述命令在机算机重启之前有效， 如要永久停止在 in /etc/selinux/config
文件中加入
set SELINUX=disabled
```
