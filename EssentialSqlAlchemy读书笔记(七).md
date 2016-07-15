## Getting Started with Alembic

alembic是一个数据库版本管理工具.安装命令为:
```python
pip install alembic
```

### 环境搭建
1. 初始化为:
	```python
	alembic init <目录>
	```

	生成的结构目录为:
	![alembic-init-structure](attachment/img/7/alembic-init-structure.png)

	- version目录: 移植脚本
	- env.py: 定义和初始化SQLAlchemy engine
	- script.py.mako: 移植模板
	- alembic.ini: 配置信息

2. 修改 alembic.ini配置文件:
	```python
	sqlalchemy.url = sqlite:///alembictest.db
	```

3. 新建./app包

4. 创建./app/db.py文件,内容为:
	```python
	from sqlalchemy import create_engine, Column, Integer, Numeric, String
	
	from sqlalchemy.ext.declarative import declarative_base
	from sqlalchemy.orm import sessionmaker
	
	engine = create_engine('sqlite:///alembictest.db')
	
	Base = declarative_base()
	```

5. 修改env.py
	```python
	import os
	import sys
	
	sys.path.append(os.getcwd())

	from ..app.db import Base
	target_metadata = Base.metadata
	#target_metadata =None		# 注销此行
	```
6. 在生成的alembic父目录中运行
	```python
	alembic revision -m "Empty Init"
	```

	这会在versions目录下生成一个*_empty_init.py文件

7. 运行
	```python
	alembic upgrade head
	```	

	生成一个空的数据库

8. 修改db.py文件,添加
	```python
	class Cookie(Base):
	    __tablename__ = 'new_cookies'
	
	    cookie_id = Column(Integer, primary_key=True)
	    cookie_name = Column(String(50), index=True)
	    cookie_recipe_url = Column(String(255))
	    cookie_sku = Column(String(55))
	    quantity = Column(Integer())
	    unit_cost = Column(Numeric(12, 2))	
	```

9. 运行如下命令:
	```python
	alembic revision --autogenerate -m "Added Cookie model"
	```
	
	这会在versions目录下生成*_added_cookie_model.py文件

10. 再次运行:
	```python
	alembic upgrade head
	```

	会根据新生成的脚本更新数据库

## 控制 Alembic
除了上面介绍的alembic的一些命令外, 还有些其他命令:
- alembic current: 查看当前版本号
- alembic history: 查看历史版本号
- alembic downgrade <versionNo> [--sql]: 降级,[输出sql语句] 
- alembic downgrade <versionNo> [--sql]: 升级,[输出sql语句]
- alembic stamp <versionNo>: 迁移标记
- 