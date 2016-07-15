## Introduction

### Core Vs. ORM
SqlAclchemy有两种使用模式:
- SQL Expression Language(Core):使用原生的SQL,是ORM的基础
- ORM: 用于领域模型

### 安装
```python
pip install pymysql	#安装驱动
pip install sqlalchemy
```

pip默认的安装站点网络访问不太稳定, 可考虑使用国内的镜像. 有两种使用方式:
- 通过pip -i参数

	```python
	pip install sqlalchemy -i http://mirrors.aliyun.com/pypi/simple --trusted-host mirrors.aliyun.com
	```
- 通过pip配置文件. Linux/Unix系统配置`~/.pip/pip.conf文件`; Windows系统配置`~/pip/pip.ini`文件

	```python
	[global]
	index-url = http://mirrors.aliyun.com/pypi/simple
	[install]
	trusted-host = mirrors.aliyun.com
	```

### create_engine 参数
- echo: True时会进行engine操作(比如sql语句)的日志记录
- encoding: 编码方式, 默认为UTF-8
- isolation_level: 隔离级别
- pool_recycle: This recycles or times out the database connections at regular intervals

```python
from sqlalchemy import create_engine
engine = create_engine('mysql+pymysql:/username:password' \
			'@host:port/dbName', pool_recycle=3600)
connection = engine.connect()
```



