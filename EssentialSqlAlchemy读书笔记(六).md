## Session和异常

### session对象状态
Session中的对象有四种状态:
- Transient: 对象不在session中
- Pending:对象通过session.add()等方法存在于session中, 但并没有flush或commit
- Persistent: 通过session持久化到数据库中
- Detached: 从session中分离出来, 但数据在数据库中存在

### 异常
- MultipleResultsFound: 当返回记录有多条,但使用比如`.one()`方法时抛出
- NoResultFound: 当没有返回记录,但使用比如`.one()`方法时抛出
- DetachedInstanceError: 当我们要获取session对象数据时, 但此对象目前处于detached状态, 不能从数据库中加载数据时抛出

### 事务
```python
session.commit
session.rollback
```

## 测试Sqlalchemy ORM

## Sqlalchemy ORM中的反射
```python
from sqlalchemy.ext.automap import automap_base
Base = automap_base()
Base.prepare(engine, reflect=True)
print(Base.classes.keys())

if isMySql:
	Cookie=Base.classes.mysql_cookies

for cookie in session.query(Cookie).limit(10):
	print(cookie.cookie_id, cookie.cookie_name)
```