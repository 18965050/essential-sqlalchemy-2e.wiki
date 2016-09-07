## Defining Schema with SQLAlchemy ORM

### 使用ORM类来定义Table
步骤:
- 继承declarative_base
- 定义 `__tablename__` 属性
- 包括一个或多个Column对象
- 确定主键由一个或多个属性组成

```python
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy import Table, Column, Integer, Numeric, String, Boolean

Base = declarative_base()

class Cookie(Base):
    __tablename__ = 'cookies'

    cookie_id = Column(Integer(), primary_key=True)
    cookie_name = Column(String(50), index=True)
    cookie_recipe_url = Column(String(255))
    cookie_sku = Column(String(55))
    quantity = Column(Integer())
    unit_cost = Column(Numeric(12, 2))
```
### Keys, Constraints, and Indexes
```python
class SomeDataClass(Base):
	__tablename__ = 'somedatatable'
	__table_args__ = (ForeignKeyConstraint(['id'], ['other_table.id']),
		CheckConstraint(unit_cost >= 0.00',
		name='unit_cost_positive'))
```

### Relationships
```python
from sqlalchemy import ForeignKey, Boolean
from sqlalchemy.orm import relationship, backref

class Order(Base):
	__tablename__ = 'orders'
	order_id = Column(Integer(), primary_key=True)
	user_id = Column(Integer(), ForeignKey('users.user_id'))
	shipped = Column(Boolean(), default=False)

	user = relationship("User", backref=backref('orders', order_by=order_id))	#建立一对多的关系. user代表User表对象


cookie = relationship("Cookie", uselist=False)		#建立一对一的关系
```

**注: 关于关系模型的更多介绍可查看官网文档(http://docs.sqlalchemy.org/en/latest/orm/basic_relationships.html)**

## Working with Data via SQLAlchemy ORM

### Session
```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

engine = create_engine('sqlite:///:memory:')

Session = sessionmaker(bind=engine)

session = Session()
```

### insert
```python
cc_cookie = Cookie(cookie_name='chocolate chip', 
                   cookie_recipe_url='http://some.aweso.me/cookie/recipe.html', 
                   cookie_sku='CC01', 
                   quantity=12, 
                   unit_cost=0.50)

session.add(cc_cookie)
session.commit()


session.flush()						#flush session
session.bulk_save_objects([c1,c2])	#保存多条记录

```

### query
```python
cookies = session.query(Cookie).all()
```

#### 控制输出的列
```python
session.query(Cookie.cookie_name, Cookie.quantity).first()
```

#### 排序
```python
for cookie in session.query(Cookie).order_by(Cookie.quantity):
	print('{:3} - {}'.format(cookie.quantity, cookie.cookie_name))
```

#### 限制输出条数
```python
query = session.query(Cookie).order_by(Cookie.quantity)[:2]

query = session.query(Cookie).order_by(Cookie.quantity).limit(2)
```

#### 内建函数和标签
```python
from sqlalchemy import func
inv_count = session.query(func.sum(Cookie.quantity)).scalar()
print(inv_count)

rec_count = session.query(func.count(Cookie.cookie_name).label('inventory_count')).first()
```

#### 过滤
```python
record = session.query(Cookie).filter(Cookie.cookie_name == 'chocolate chip').first()
print(record)

record = session.query(Cookie).filter_by(cookie_name='chocolate chip').first()
print(record)
```

#### 过滤
```python
from sqlalchemy import and_, or_, not_
query = session.query(Cookie).filter(
    Cookie.quantity > 23,
    Cookie.unit_cost < 0.40
)
for result in query:
    print(result.cookie_name)

from sqlalchemy import and_, or_, not_
query = session.query(Cookie).filter(
    or_(
        Cookie.quantity.between(10, 50),
        Cookie.cookie_name.contains('chip')
    )
)
for result in query:
    print(result.cookie_name)
```

### update
```python
query = session.query(Cookie)
cc_cookie = query.filter(Cookie.cookie_name == "chocolate chip").first()
cc_cookie.quantity = cc_cookie.quantity + 120
session.commit()
print(cc_cookie.quantity)

query = session.query(Cookie)
query = query.filter(Cookie.cookie_name == "chocolate chip")
query.update({Cookie.quantity: Cookie.quantity - 20})
```

### delete
```python
query = session.query(Cookie)
query = query.filter(Cookie.cookie_name == "dark chocolate chip")
dcc_cookie = query.one()
session.delete(dcc_cookie)
session.commit()

query = session.query(Cookie)
query = query.filter(Cookie.cookie_name == "molasses")
query.delete()
```

### join
```python
query = session.query(Order.order_id, User.username, User.phone,
	Cookie.cookie_name, LineItem.quantity,
	LineItem.extended_cost)
query = query.join(User).join(LineItem).join(Cookie)
results = query.filter(User.username == 'cookiemon').all()
print(results)
```

### group
```python
query = session.query(User.username, func.count(Order.order_id))
query = query.outerjoin(Order).group_by(User.username)
for row in query:
	print(row)
```

### chain
```python
def get_orders_by_customer(cust_name, shipped=None, details=False):
    query = session.query(Order.order_id, User.username, User.phone)
    query = query.join(User)
    if details:
        query = query.add_columns(Cookie.cookie_name, LineItem.quantity,
                          LineItem.extended_cost)
        query = query.join(LineItem).join(Cookie)
    if shipped is not None:
        query = query.filter(Order.shipped == shipped)
    results = query.filter(User.username == cust_name).all()
    return results
```

### 原生SQL
```python
from sqlalchemy import text
query = session.query(User).filter(text("username='cookiemon'"))
print(query.all())
```