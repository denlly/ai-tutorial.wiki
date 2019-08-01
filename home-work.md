# 大数据阶段作业

要求：

* 1、抓取地震⽹所有数据并妥善保存
* 2、整理抓取到的数据
* 3、使⽤算法统计分布，试着找到⼀些规律
* 4、并使⽤学到的⼤数据算法预测下⼀次强烈地震的时间、地点及强度

数据爬取地址：

http://www.ceic.ac.cn/history

数据接⼝：

* http://www.ceic.ac.cn/ajax/search?
* http://www.ceic.ac.cn/ajax/search?page=1&&start=&&end=&&jingdu1=&&jingdu2=&&weidu1=&&
weidu2=&&height1=&&height2=&&zhenji1=&&zhenji2=&&callback=jQuery180025983485139329
62_1563788170419&_=

安装basemap的⽅法（根据你的具体环境决定安装⽅法）

1、在anaconda环境下安装basemap

> conda install -c scitools basemap

2、在Mac系统下的纯python环境下安装basemap的⽅法：

> brew install geos
> pip3 install https://github.com/matplotlib/basemap/archive/v1.1.0.tar.gz

中国⾏政区地图下载：https://gadm.org/download_country_v3.html
下载 Shapefile 格式的地图

# 大数据设计方案

## 概述

spark是实时⼤数据分析、挖掘的流⾏⽅案，hadoop是⼤数据存储和运⾏的流⾏⽅案，本demo主要表
述⽤spark + hadoop如何做⼤数据挖掘的通⽤⽅案，包含了，包括了环境资源整合、spark和hadoop
的整合，各部分模块的关系，并给出了可⽤的java 代码框架，和可运⾏的demo代码。

## ⼀、设计背景
为了满⾜⼤数据实时挖掘的需要

## ⼆、设计要求：

1、数据存储

* A、⼤数据存储标准 -- 系统需要满⾜以 T 基本的数据存储量设计标准。
* B、规模可伸缩 -- 平台的规模可以平衡伸缩扩展
* C、数据可以快速运算 -- 数据必须是⽀持快速运算得出结果的

## 三、架构⽅案
### 1、架构图

⼤数据挖掘、分析的的通⽤流程如下：

1. 先是数据采集，这⾥我们叫做原始数据
2. 采集完之后，数据经过数据清洗模块，进⾏清洗
3. 清洗完之后，会被数据挖掘模块进⾏运算
4. 数据挖掘模块运⾏的结果，会⽣成相关的可⽤模型
5. 这些模型对象往往被保存到模型服务器⾥⾯
6. 然后业务服务器就从模型服务器⾥⾯获取相关的模型进⾏运算。

### 2、数据清洗模块

### 3、数据挖掘模块

### 4、算法运⾏服务器

### 5、数据服务器

### 