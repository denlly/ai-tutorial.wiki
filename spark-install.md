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
```

上述命令在机算机重启之前有效， 如要永久停止在 in /etc/selinux/config
文件中加入
set SELINUX=disabled

# 安装 Apache Spark
默认你安装过 JDK、 Hadoop 和Hive

如上所述， Spark可以使用YARN或Mesos作为集群管理器进行部署，
但也允许简单的独立部署。

可以通过根据环境下载和编译源代码， 或者仅使用预构建的二进制
文件来安装Spark。 为简化起见， 我们将使用预先构建的二进制文件。 对
于standalone Spark cluster， 我们需要做的就是在集群的每个节点上放置
预构建的Spark二进制文件。 Apache Spark， Java JRE和Scala有两个重要
的要求。

注意： Spark在安装过程中会安装Scala， 因此我们只需要确保已安
装Java和Python即可。 从2.0版开始， Spark默认使用Scala 2.11构建。

## 下载 Spark 软件

```
cd /opt
sudo wget http://www-eu.apache.org/dist/spark/spark-2.3.2/spark-2.3.2-binhadoop2.7.tgz
```

打开tgz文件。
> sudo tar -xzf spark-2.3.2-bin-hadoop2.7.tgz
> sudo chown -R hadoop spark-2.3.2-bin-hadoop2.7
> sudo chgrp -R hadoop spark-2.3.2-bin-hadoop2.7

## 创建symlink
这样可以通过链接我们想要使用的版本来使用多个Spark版本
ln -s spark-2.3.2-bin-hadoop2.7 spark 59启动单个SPARK：
可以手动开启Spark cluster （使用script)

```
cd /opt/spark
ls
bin examples LICENSE python RELEASE yarn
conf jars licenses R sbin
data kubernetes NOTICE README.md spark-2.3.2-bin-hadoop2.7

./bin/spark-shell
2018-10-06 13:53:33 WARN NativeCodeLoader:62 - Unable to load native-hadoop lib
rary for your platform... using builtin-java classes where applicable
Setting default log level to "WARN".
To adjust logging level use sc.setLogLevel(newLevel). For SparkR, use setLogLeve
l(newLevel).
Spark context Web UI available at http://master.hadoop.lan:4040
Spark context available as 'sc' (master = local[*], app id = local-
1538859218564 ).
Spark session available as 'spark'.
Welcome to
____ __
/ __/__ ___ _____/ /__
_\ \/ _ \/ _ `/ __/ '_/
/___/
.__/\_,_/_/ /_/\_\ version 2.3.2
/_/
Using Scala version 2.11.8 (Java HotSpot(TM) 64-Bit Server VM, Java 1.8.0_171)
Type in expressions to have them evaluated.
Type :help for more information.
scala>
```

Spark的主要抽象是一个名为Dataset的分布式项目集。
可以从Hadoop InputFormats（例如HDFS文件） 或通过转换其他数据集来创建数
据集。 如从Spark源目录中的README文件的文本中创建一个新的数据集：

```
scala> val textFile = spark.read.textFile("README.md")
2018-10-06 13:53:58 WARN General:96 - Plugin (Bundle) "org.datanucleus.api.jdo"
is already registered. Ensure you dont have multiple JAR versions of the same p
lugin in the classpath. The URL "file:/opt/spark/jars/datanucleus-api-jdo-3.2.6.
jar" is already registered, and you are trying to register an identical plugin l
ocated at URL "file:/opt/spark-2.3.2-bin-hadoop2.7/jars/datanucleus-api-jdo-3.2.
6.jar."
2018-10-06 13:53:58 WARN General:96 - Plugin (Bundle) "org.datanucleus.store.rd
bms" is already registered. Ensure you dont have multiple JAR versions of the sa
me plugin in the classpath. The URL "file:/opt/spark/jars/datanucleus-rdbms-3.2.
9.jar" is already registered, and you are trying to register an identical plugin
located at URL "file:/opt/spark-2.3.2-bin-hadoop2.7/jars/datanucleus-rdbms-3.2.
9.jar."
2018-10-06 13:53:58 WARN General:96 - Plugin (Bundle) "org.datanucleus" is alre
ady registered. Ensure you dont have multiple JAR versions of the same plugin in
the classpath. The URL "file:/opt/spark-2.3.2-bin-hadoop2.7/jars/datanucleus-co
re-3.2.10.jar" is already registered, and you are trying to register an identica
l plugin located at URL "file:/opt/spark/jars/datanucleus-core-3.2.10.jar."
2018-10-06 13:54:02 WARN ObjectStore:6666 - Version information not found in me
tastore. hive.metastore.schema.verification is not enabled so recording the sche
ma version 1.2.0
2018-10-06 13:54:02 WARN ObjectStore:568 - Failed to get database default, retu
rning NoSuchObjectException
2018-10-06 13:54:02 WARN ObjectStore:568 - Failed to get database global_temp,
returning NoSuchObjectException
textFile: org.apache.spark.sql.Dataset[String] = [value: string]62
scala> textFile.count() // Number of items in this Dataset
res0: Long = 103 // May be different from yours as README.md will
change over time, similar to other outputs
scala> textFile.first() // First item in this Dataset
res1: String = # Apache Spark
scala> val linesWithSpark = textFile.filter(line => line.contains("Spark"))
linesWithSpark: org.apache.spark.sql.Dataset[String] = [value: string]
scala> textFile.filter(line => line.contains("Spark")).count() // How many
lines contain "Spark"?
res2: Long = 20
https://spark.apache.org/docs/latest/api/scala/index.html#org.apache.spark.s
ql.Dataset
scala> textFile.map(line => line.split(" ").size).reduce((a, b) => if (a > b) a
else b)
res3: Int = 226
```

现在让我们将这个数据集转换为新数据集。 我们调用filter来返回一个
新的数据集， 其中包含文件中项目的子集。

```
scala> val linesWithSpark = textFile.filter(line => line.contains("Spark"))
linesWithSpark: org.apache.spark.sql.Dataset[String] = [value: string]
scala> textFile.filter(line => line.contains("Spark")).count() // How many
lines contain "Spark"?
res2: Long = 20
scala> textFile.map(line => line.split(" ").size).reduce((a, b) => if (a > b) a
else b)
res3: Int = 2264
scala> import java.lang.Math
import java.lang.Math
scala> textFile.map(line => line.split(" ").size).reduce((a, b) => Math.max(a, b))
res4: Int = 22
scala> val wordCounts = textFile.flatMap(line => line.split("
")).groupByKey(identity).count()
wordCounts: org.apache.spark.sql.Dataset[(String, Long)] = [value: string,
count(1): bigint]
scala> wordCounts.collect()
res5: Array[(String, Long)] = Array((online,1), (graphs,1), (["Parallel,1), (["Building,1), (thread,1),
(documentation,3), (command,,2), (abbreviated,1), (overview,1), (rich,1), (set,2), (-DskipTests,1),
(name,1), (page](http://spark.apache.org/documentation.html).,1), (["Specifying,1), (stream,1),
(run:,1), (not,1), (programs,2), (tests,2), (./dev/run-tests,1), (will,1), ([run,1), (particular,2), (option,1),
(Alternatively,,1), (by,1), (must,1), (using,5), (you,4), (MLlib,1), (DataFrames,,1), (variable,1),
(Note,1), (core,1), (more,1), (protocols,1), (guidance,2), (shell:,2), (can,7), (site,,1), (systems.,1),
(Maven,1), ([building,1), (configure,1), (for,12), (README,1), (Interactive,2), (how,3),
([Configuration,1), (Hive,2), (system,1), (provides,1), (Hadoop-supported,1), (pre-built,1...
scala>
```

Spark还支持将数据集提取到群集范围的内存缓存中。 这在重复访问数据
时非常有用， 例如查询小的“热” 数据集或运行像PageRank这样的迭代算
法时。 举个简单的例子， 让我们标记要缓存的linesWithSpark数据集：

```
scala> linesWithSpark.cache()
res6: linesWithSpark.type = [value: string]
scala> linesWithSpark.count()
res7: Long = 20
scala> linesWithSpark.count()
res8: Long = 20
```
自我包含的应用程序
假设使用Spark API编写一个自我包含的应用程序。 我们将在Scala
（使用sbt） ， Java（使用Maven） 和Python（pip） 中使用简单的应用
程序。

```
scala> /* SimpleApp.scala */
| import org.apache.spark.sql.SparkSession
import org.apache.spark.sql.SparkSession
scala>
scala> object SimpleApp {
| def main(args: Array[String]) {
| val logFile = "/opt/spark/README.md" // Should be some file on your system
| val spark = SparkSession.builder.appName("Simple Application").getOrCreate()
| val logData = spark.read.textFile(logFile).cache()
| val numAs = logData.filter(line => line.contains("a")).count()
| val numBs = logData.filter(line => line.contains("b")).count()
| println(s"Lines with a: $numAs, Lines with b: $numBs")
| spark.stop()
| }
| }
defined object SimpleApp
```
退出， 用如下命令：

```
:quit
```

### 选项1: 手动启动Cluster

启动SPARK主站进程：

在spark目录中， 你需要将节点设置为主节点
./sbin/start-master.sh

一旦主机启动， 会看到它打印出主URL， 供其他服务或从机连接， 即
spark： // HOST： PORT。 还有一个管理门户网站， 默认情况下运行在
http： // localhost： 8080 - 你也可以在这里找到Spark主网址。

启动从站进程：

用于在第二个节点上启动从属进程， 同时位于spark目录中
./sbin/start-slave.sh <master-spark-URL>

同样， 可以根据需要启动尽可能多的从站 - 拥有二进制文件， 然后启动
从站， 使它们连接到主站。 新启动的从站工人将出现在主站的仪表板上

### 选项2: Start cluster using the launch scripts

要使用launch scripts启动Spark standalone cluster， 需要在spark目录中创
建conf / slave文件， 该目录必须有成为集群一部分的所有计算机的
hostnames， 用于启动Spark工作程序。

注意: 主节点通过ssh访问每个工作机器。 如果没有将密钥复制到从属
节点， 也可以通过设置SPARK_SSH_FOREGROUND环境变量来串行
提供密码。 如果conf / slaves不存在， 则启动脚本默认为单个计算机
（localhost） ， 对测试很有用。

准备好conf / slave后， 可以通过从主节点执行以下shell脚本
（来自spark-directory / sbin） 来启动或停止集群

sbin / start-master.sh
在执行脚本的机器上启动主实例。

sbin / start-slaves.sh
在conf / slaves文件中指定的每台机器上启动从属实例。

sbin / start- slave.sh
在执行脚本的机器上启动从属实例。

sbin / start-all.sh - 如上所述启动主服务器和许多服务器.

sbin/stop-master.sh
停止 通过
sbin / start-master.sh

脚本启动的master。
sbin / stop-slaves.sh

停止conf / slaves文件中指定的机器上的所有从属实例。
sbin / stop-all.sh

停止两者 如上所述的主人和从属。
注意： 必须在要运行Spark master的计算机上执行这些脚本

## 添加SPARK_HOME

最后， 通过在spark项目根目录下添加SPARK_HOME来更新$ PATH， 在〜
/ .bashrc（或〜/ .zshrc） 文件中添加以下行

```
export SPARK_HOME=/opt/spark
export PATH=$SPARK_HOME/bin:$PATH
```
可以通过在conf / spark-env.sh文件中设置各种环境变量来进一步配置（可选）
Spark集群。 开始使用时， 使用conf / spark-env.sh.template创建env文件， 并
将其复制到所有工作机器使设置生效。

# 第四步： 安装PySpark
PySpark Shell
Apache Spark 提供一种交互式随时可用的Python shell， 这是Python API访问
Spark的核心 (初始化SparkContext).
执行以下命令来启动 –该脚本自动将 bin/pyspark 包添加到 PYTHONPATH。
bin/PySpark