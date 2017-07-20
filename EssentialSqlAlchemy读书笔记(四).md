## 异常和事务

sql操作的异常有很多, 但最普通的异常为AttributeError和IntegrityError

### AttributeError
当访问某个不存在的字段是就会抛出AttributeError
```python
s = select([users.c.username])
results = connection.execute(s)
for result in results:
    print(result.username)
    print(result.password)		# 只select username,访问password时抛出AttributeError
```

### IntegrityError
当操作不符合SQL规范时, 抛出IntegrityError
```python
ins = insert(users).values(
	username="cookiemon",
	email_address="damon@cookie.com",
	phone="111-111-1111",
	password="password"
)
result = connection.execute(ins)	# username要求unique, insert操作破坏了此规则
```

### 异常处理
使用`try/except`语句

### 事务
```python
transaction = connection.begin()
transaction.commit()
transaction.rollback()
```

## Test
使用unittest模块进行单元测试

### 使用mock
mock在python2中需要单独安装
```python
pip install mock
```

在python3中, 它已经被集成到unittest中了

```python
@mock.patch('app.dal.connection')	# 对app.dal.connection对象进行mock
def test_orders_by_customer(self, mock_conn):	#mock_conn为上面装饰器返回的mock对象
    mock_conn.execute.return_value.fetchall.return_value = self.cookie_orders	#填充mock查询结果
    results = get_orders_by_customer('cookiemon')
    self.assertEqual(results, self.cookie_orders)
```

## Reflection
反射可将数据库中已经存在的对象反射成为python对象
```python
artist = Table('artist', metadata, autoload=True, autoload_with=engine)

print(artist.columns.keys())

from sqlalchemy import select
s = select([artist]).limit(10)
print(engine.execute(s).fetchall())
```

需要注意的是, 表之间的关联关系(比如外键)等不能被反射出来, 需要手动添加
```python
album = Table('Album', metadata, autoload=True, autoload_with=engine)
print(metadata.tables['album'])

#输出
Table('album',
	MetaData(bind=None),
	Column('AlbumId', INTEGER(), table=<album>, primary_key=True, nullable=False),
	Column('Title', NVARCHAR(length=160), table=<album>, nullable=False),
	Column('ArtistId', INTEGER(), table=<album>, nullable=False),     		#ArtistId应该对应artist表中的外键
schema=None)		
)

#需要手动添加
from sqlalchemy import ForeignKeyConstraint
album.append_constraint(ForeignKeyConstraint(['ArtistId'], ['artist.ArtistId']))
```

要反射整个数据库可使用:
```python
metadata.reflect(bind=engine)

metadata.tables.keys()		#查看反射结果
```

反射并不保证所有对象都反射成功