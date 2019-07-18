# 内容

1. SPARK 案例 
2. SPARK SQL 案例 
3. PYSPARK (PYTHON SPARK) 实用案例 
4. Python Jupyter notebook 和 Spark 结合。

# 学习资料

学生课后阅读：

（1）资料1

https://spark.apache.org/docs/latest/sql-programming-guide.html#sql

后期查询有中文版本参考：

http://spark.apachecn.org/docs/cn/2.2.0/sql-programming-guide.html

（2）大数据竞赛平台-Kaggle（需要自己去查阅相关资料辅助理解）

https://www.kaggle.com/competitions


# 操作过程

从kaggle下载CTR (Click Through Rate)数据。
我已上传到谷歌硬盘上project文件夹ctr_data.zip。

网址为：https://drive.google.com/drive/u/0/folders/1mNNUNr4iX8qnfTjhfcht_DkdAFe3RF0c

1.unzip  ctr_data.zip

2.把train.csv 放到/opt/hadoop/git/ctr目录内。

直播课补充 zip数据下载后：

第一步	unzip zip

第二步	gunzip gz

第三步	mv csv

第四步	head -3 train.csv

```
cd /opt/spark

bin/spark-shell



scala> val df = spark.read.option("header", true).option("inferSchema", true).csv("/opt/hadoop/git/ctr/train.csv/")

2018-10-24 05:19:20 WARN General:96 - Plugin (Bundle) "org.datanucleus.api.jdo" is already registered. Ensure you dont have multiple JAR versions of the same plugin in the classpath. The URL "file:/opt/spark/jars/datanucleus-api-jdo-3.2.6.jar" is already registered, and you are trying to register an identical plugin located at URL "file:/opt/spark-2.3.2-bin-hadoop2.7/jars/datanucleus-api-jdo-3.2.6.jar."

2018-10-24 05:19:20 WARN General:96 - Plugin (Bundle) "org.datanucleus.store.rdbms" is already registered. Ensure you dont have multiple JAR versions of the same plugin in the classpath. The URL "file:/opt/spark/jars/datanucleus-rdbms-3.2.9.jar" is already registered, and you are trying to register an identical plugin located at URL "file:/opt/spark-2.3.2-bin-hadoop2.7/jars/datanucleus-rdbms-3.2.9.jar."

2018-10-24 05:19:20 WARN General:96 - Plugin (Bundle) "org.datanucleus" is already registered. Ensure you dont have multiple JAR versions of the same plugin in the classpath. The URL "file:/opt/spark-2.3.2-bin-hadoop2.7/jars/datanucleus-core-3.2.10.jar" is already registered, and you are trying to register an identical plugin located at URL "file:/opt/spark/jars/datanucleus-core-3.2.10.jar."

2018-10-24 05:19:23 WARN ObjectStore:568 - Failed to get database global_temp, returning NoSuchObjectException

df: org.apache.spark.sql.DataFrame = [id: decimal(20,0), click: int ... 22 more fields]

```
创建一个Spark DataFrame - Spark集群上的一个只读的， 不可变的，表格式的分布式数据结构。 使用.printSchema() 可以看到推断的模式
```
scala> df.printSchema()

root		
|-- id: decimal(20,0) (nullable = true)		
|-- click: integer (nullable = true)		
|-- hour: integer (nullable = true)		
|-- C1: integer (nullable = true)		
|-- banner_pos: integer (nullable = true)		
|-- site_id: string (nullable = true)		
|-- site_domain: string (nullable = true)		
|-- site_category: string (nullable = true)		
|-- app_id: string (nullable = true)		
|-- app_domain: string (nullable = true)		
|-- app_category: string (nullable = true)		
|-- device_id: string (nullable = true)		
|-- device_ip: string (nullable = true)		
|-- device_model: string (nullable = true)		
|-- device_type: integer (nullable = true)		
|-- device_conn_type: integer (nullable = true)		
|-- C14: integer (nullable = true)		
|-- C15: integer (nullable = true)		
|-- C16: integer (nullable = true)		
|-- C17: integer (nullable = true)		
|-- C18: integer (nullable = true)		
|-- C19: integer (nullable = true)	13	
|-- C20: integer (nullable = true)		
|-- C21: integer (nullable = true)		
```

为了优化DBFS的查询性能，可以将CSV文件转换为Parquet格式。 Parquet是一种列式文件格式，允许使用Spark SQL或大多数MPP查询引擎高效查询大数据。有关如何针对Parquet优化Spark的更多信息，请参阅Apache Spark如何使用

Parquet元数据执行快速计数（在qq群文件里）。


scala> df.coalesce(4).write.mode("overwrite").parquet("/opt/hadoop/git/ctr/train") 出现新的☞ 文件夹/ "/opt/hadoop/git/ctr/train”

现在可以在Parquet文件上创建一个名为impression的Spark SQL临时VIEW

进入python – pyspark

```
cd /opt/spark

bin/pyspark
```
注意：python 和 pyspark 的区别：
Pyspark 在python基础上自动加上展开和SPARK的对话， 及加载相关软件包（PYSPARK）。你也可以用python然后人为展开会话，人工加载PYSPARK软
件包。这里有演示两种办法。
```
impression = spark.read.parquet("/opt/hadoop/git/ctr/train/")

impression.createOrReplaceTempView("impression")
```

或者和
```
impression.createOrReplaceGlobalTempView("impression")
```

-- Calculate CTR by Banner Position

```
select banner_pos,
   sum(case when click = 1 then 1 else 0 end) / (count(1) * 1.0) as CTR
from impression
group by 1
order by 1
>>> impression = spark.read.parquet("/opt/hadoop/git/ctr/train/") 2018-10-28 04:25:33 WARN ObjectStore:568 - Failed to get database global_temp, returning NoSuchObjectException

>>>impression.createOrReplaceTempView("impression")

>>>spark.sql("select banner_pos, sum(case when click = 1 then 1 else 0 end) / (count(1) * 1.0) as CTR from impression group by 1 order by 1").show()

```
+	----------+-------------------	+
|banner_pos|	CTR|
+	----------+-------------------	+
|	0|0.16427235835338114|
|	1|0.18361449459522754|
|	2|0.11922159833858934|
|	3|0.18280098280098280|
|	4|0.18535825545171340|
|	5|0.12149532710280374|
|	7|0.32010005278013631|
+	----------+-------------------	+

--Calculate CTR by Hour of the day select substr(hour, 7) as hour,
sum(case when click = 1 then 1 else 0 end) / (count(1) * 1.0) as CTR from impression
group by 1 order by 1

>>>spark.sql("select substr(hour, 7) as hour,sum(case when click = 1 then 1 else 0 end) / (count(1) * 1.0) as CTR from impression group by 1 order by 1").show()

+----+-------------------+	
|hour|	CTR|	
+----+-------------------+	
|	00|0.18035135793880106|	
|	01|0.18577373312320265|	
|	02|0.17610773780703247|	
|	03|0.17419930364595879|	
|	04|0.15956741795010631|	
|	05|0.16338736309889268|	
|	06|0.16811639586712300|	
|	07|0.17919031582936429|	
|	08|0.16320463453076521|	
|	09|0.16010404142328175|	
|	10|0.16125591518692991|	
|	11|0.17043668613850819|	
|	12|0.17073260960676862|	
|	13|0.16843427260510815|	
|	14|0.17744843588823151|	
|	15|0.18120976909055444|	
|	16|0.17944523696306863|	
|	17|0.17326500214089293|	
|	18|0.16817221741350856|	
|	19|0.16399552428454930|	
+----+-------------------+	19
only showing top 20 rows	

安装Jupiter notebook


-bash-4.2$ sudo pip install --upgrade pip

[sudo] password for hadoop:

Collecting pip

Downloading

https://files.pythonhosted.org/packages/c2/d7/90f34cb0d83a6c5631cf71dfe64cc105

4598c843a92b400e55675cc2ac37/pip-18.1-py2.py3-none-any.whl (1.3MB)

100% |████████████████████████████████| 1.3MB

14.2MB/s

Installing collected packages: pip

Found existing installation: pip 18.0

Uninstalling pip-18.0:

Successfully uninstalled pip-18.0

Successfully installed pip-18.1

-bash-4.2$

```

## 安装juptyer notebook 

> sudo pip install jupyter

### 设置(PYTHON) jupyter notebook 服务器：

一般来说， (PYTHON) jupyter notebook 只在运行计算机上运行， (PYTHON)
jupyter notebook 服务器能从别的机器上用浏览器软件用。下面是如何设置：

root运行下面命令会在~/.jupyter文件夹里产生参数程序
（jupyter_notebook_config.py) jupyter notebook --generate-config
然后修改jupyter_notebook_config.py

c.NotebookApp.ip='0.0.0.0' #外部IP地址客户端可以访问
c.NotebookApp.notebook_dir = '/root/jupyter_nb' #本地notebook访问目录
c.NotebookApp.open_browser = False #启动时不再默认从本地浏览器打开
c.NotebookApp.port = 8888 #可自行指定一个端口， 访问时使用该端口
c.NotebookApp.allow_origin = '*'#允许来自任何方

```
Root用户的/root/.bashrc


#.bashrc

#User specific aliases and functions

alias rm='rm -i'

alias cp='cp -i'

alias mv='mv -i'

#Source global definitions if [ -f /etc/bashrc ]; then

. /etc/bashrc

fi

export HADOOP_HOME=/opt/hadoop

export HADOOP_COMMON_HOME=$HADOOP_HOME export HADOOP_HDFS_HOME=$HADOOP_HOME export HADOOP_MAPRED_HOME=$HADOOP_HOME export HADOOP_YARN_HOME=$HADOOP_HOME

export HADOOP_OPTS="-Djava.library.path=$HADOOP_HOME/lib/native" export HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_HOME/lib/native export PATH=$PATH:$HADOOP_HOME/sbin:$HADOOP_HOME/bin

export HIVE_HOME=/opt/hadoop/hive export PATH=$HIVE_HOME/bin:$PATH #Spark and jupyter with pyspark

export SPARK_HOME=/opt/spark

export PATH=$SPARK_HOME/bin:$PATH

export PYSPARK_DRIVER_PYTHON=jupyter	23	
export PYSPARK_DRIVER_PYTHON_OPTS='notebook --allow-root'		

```

设置使用密码：
> jupyter notebook password
> 设密码为123456

用root用户登录，然后：
nohup jupyter -notebook --allow-root& 即在后台运行，挂机不间断。

```
安装图像显示软件包 python matplotlib：


-bash-4.2$ sudo pip install --ignore-installed matplotlib

Collecting matplotlib

Using cached https://files.pythonhosted.org/packages/59/08/04933377dc4500e3698e93f9113dc3624874e0914f4c85767ecb5b389084/matplotlib-2.2.3-cp27-cp27mu-manylinux1_x86_64.whl

Collecting python-dateutil>=2.1 (from matplotlib)

Using cached https://files.pythonhosted.org/packages/74/68/d87d9b36af36f44254a8d512cbfc48369103a3b9e474be9bdfe536abfc45/python_dateutil-2.7.5-py2.py3-none-any.whl

Collecting subprocess32 (from matplotlib)

Using cached https://files.pythonhosted.org/packages/be/2b/beeba583e9877e64db10b52a96915afc0feabf7144dcbf2a0d0ea68bf73d/subprocess32-3.5.3.tar.gz Collecting cycler>=0.10 (from matplotlib)

Using cached https://files.pythonhosted.org/packages/f7/d2/e07d3ebb2bd7af696440ce7e754c59dd546ffe1bbe732c8ab68b9c834e61/cycler-0.10.0-py2.py3-none-any.whl Collecting six>=1.10 (from matplotlib)

Using cached https://files.pythonhosted.org/packages/67/4b/141a581104b1f6397bfa78ac9d43d8ad29a7ca43ea90a2d863fe3056e86a/six-1.11.0-py2.py3-none-any.whl Collecting backports.functools-lru-cache (from matplotlib)

Using cached https://files.pythonhosted.org/packages/03/8e/2424c0e65c4a066e28f539364deee49b6451f8fcd4f718fefa50cc3dcf48/backports.functools_lru_cache-1.5-

py2.py3-none-any.whl

Collecting pytz (from matplotlib)

Downloading https://files.pythonhosted.org/packages/f8/0e/2365ddc010afb3d79147f1dd544e5ee24bf4ece58ab99b16fbb465ce6dc0/pytz-2018.7-py2.py3-none-any.whl (506kB)

100% |████████████████████████████████| 512kB 1.1MB/s

Collecting pyparsing!=2.0.4,!=2.1.2,!=2.1.6,>=2.0.1 (from matplotlib)

Using cached https://files.pythonhosted.org/packages/71/e8/6777f6624681c8b9701a8a0a5654f3eb56919a01a78e12bf3c73f5a3c714/pyparsing-2.3.0-py2.py3-none-any.whl

Collecting numpy>=1.7.1 (from matplotlib)

Downloading https://files.pythonhosted.org/packages/9e/eb/c9eda9f4865d669e0bb37ce5c780e86c63daa54ca827b95a171429012d08/numpy-1.15.3-cp27-cp27mu-manylinux1_x86_64.whl (13.8MB)

100% |████████████████████████████████| 13.8MB 289kB/s

Collecting kiwisolver>=1.0.1 (from matplotlib)

Using cached https://files.pythonhosted.org/packages/3a/62/a8c9bef3059d55ab38e41fe9cba4fad773bfc04e47290bab84db1c18262e/kiwisolver-1.0.1-cp27-cp27mu-manylinux1_x86_64.whl

Collecting setuptools (from kiwisolver>=1.0.1->matplotlib)

Using cached https://files.pythonhosted.org/packages/82/a1/ba6fb41367b375f5cb653d1317d8ca263c636cff6566e2da1b0da716069d/setuptools-40.5.0-py2.py3-none-any.whl

ipapython 4.5.4 has requirement dnspython>=1.15, but you'll have dnspython 1.12.0 which is incompatible.

Installing collected packages: six, python-dateutil, subprocess32, cycler, backports.functools-lru-cache, pytz, pyparsing, numpy, setuptools, kiwisolver, matplotlib Running setup.py install for subprocess32 ... done

Successfully installed backports.functools-lru-cache-1.5 cycler-0.10.0 kiwisolver-1.0.1 matplotlib-2.2.3 numpy-1.15.3 pyparsing-2.3.0 python-dateutil-2.7.5 pytz-2018.7
```
每次安装后，一定要检验：

```
-bash-4.2$ python -c "import matplotlib"
-bash-4.2$
```

安装pandas python 软件包：
```
[root@master ~]# pip install pandas --upgrade Collecting pandas

Downloading

https://files.pythonhosted.org/packages/b7/e3/f52d484244105fa3d558ce8217a5190c

d3d40536076bef66d92d01566325/pandas-0.23.4-cp27-cp27mu-

manylinux1_x86_64.whl (8.9MB)

100% |████████████████████████████████| 8.9MB 228kB/s Requirement already satisfied, skipping upgrade: pytz>=2011k in /usr/lib/python2.7/site-packages (from pandas) (2018.7)

Requirement already satisfied, skipping upgrade: numpy>=1.9.0 in /usr/lib64/python2.7/site-packages (from pandas) (1.15.3)

Requirement already satisfied, skipping upgrade: python-dateutil>=2.5.0 in /usr/lib/python2.7/site-packages (from pandas) (2.7.5)

Requirement already satisfied, skipping upgrade: six>=1.5 in /usr/lib/python2.7/site-packages (from python-dateutil>=2.5.0->pandas) (1.11.0) Installing collected packages: pandas

Successfully installed pandas-0.23.4

```

检验：
[root@master ~]# python -c "import pandas"

安装后完成环境搭建
发现hadoop 出了一点问题：


