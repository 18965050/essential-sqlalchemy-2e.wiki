## 使用SqlAlchemy Core

### insert
```python
ins = cookies.insert().values(
cookie_name="chocolate chip",
cookie_recipe_url="http://some.aweso.me/cookie/recipe.html",
cookie_sku="CC01",
quantity="12",
unit_cost="0.50"
)

print(ins)

from sqlalchemy import insert
ins = insert(cookies).values(
	cookie_name="chocolate chip",
	cookie_recipe_url="http://some.aweso.me/cookie/recipe.html",
	cookie_sku="CC01",
	quantity="12",
	unit_cost="0.50"
)

ins = cookies.insert()
result = connection.execute(ins, cookie_name='dark chocolate chip',
                            cookie_recipe_url='http://some.aweso.me/cookie/recipe_dark.html',
                            cookie_sku='CC02',
                            quantity='1',
                            unit_cost='0.75')

inventory_list = [
    {
        'cookie_name': 'peanut butter',
        'cookie_recipe_url': 'http://some.aweso.me/cookie/peanut.html',
        'cookie_sku': 'PB01',
        'quantity': '24',
        'unit_cost': '0.25'
    },
    {
        'cookie_name': 'oatmeal raisin',
        'cookie_recipe_url': 'http://some.okay.me/cookie/raisin.html',
        'cookie_sku': 'EWW01',
        'quantity': '100',
        'unit_cost': '1.00'
    }
]

result = connection.execute(ins, inventory_list)
```

### query
```python
s = select([cookies])		#读取cookies表中所有记录
# s = select([cookies.c.cookie_name, cookies.c.quantity])	#读取指定的column
rp = connection.execute(s)
results = rp.fetchall()

s = cookies.select()
rp = connection.execute(s)
results = rp.fetchall()
```

#### ResultProxy
ResultProxy是对DBAPI cursor对象的封装, 目的是为了更好的操作返回记录. 比如:
```python
first_row = results[0]
first_row[1]
first_row.cookie_name
first_row[cookies.c.cookie_name]
```

其有些有用的方法:
- first(): 返回第一条记录
- fetchone(): 返回一条记录
- fetchall(): 返回所有记录
- keys(): 返回column名称集合

#### 排序
```python
s = select([cookies.c.cookie_name, cookies.c.quantity])
s = s.order_by(cookies.c.quantity)
rp = connection.execute(s)
for cookie in rp:
	print('{} - {}'.format(cookie.quantity, cookie.cookie_name))

s = select([...]).order_by(...)

from sqlalchemy import desc
s = select([cookies.c.cookie_name, cookies.c.quantity])
s = s.order_by(desc(cookies.c.quantity))		#反向排序
```

#### 限制记录数
```python
s = select([cookies.c.cookie_name, cookies.c.quantity])
s = s.order_by(cookies.c.quantity)
s = s.limit(2)
rp = connection.execute(s)
print([result.cookie_name for result in rp])
```

#### 内建的sql函数和标签
sqlalchemy提供的内建sql函数在`alchemy.sql.functions`模块中
```python
from sqlalchemy.sql import func
s = select([func.sum(cookies.c.quantity)])
rp = connection.execute(s)
print(rp.scalar())
```

#### 过滤(where子句)
```python
s = select([cookies]).where(cookies.c.cookie_name == 'chocolate chip')		
rp = connection.execute(s)
record = rp.first()
print(record.items())

s = select([cookies]).where(cookies.c.cookie_name.like('%chocolate%'))
rp = connection.execute(s)
for record in rp.fetchall():
	print(record.cookie_name)
```

从句元素:
![generic-type-presentation](attachment/img/3/clause-element.png)

#### 操作符
`==`操作符当比较值为None时会转换为`is null` sql语句

可通过`sqlalchemy.cast`进行类型转换:
```python
from sqlalchemy import cast
s = select([cookies.c.cookie_name,
	cast((cookies.c.quantity * cookies.c.unit_cost),
	Numeric(12,2)).label('inv_cost')])

for row in connection.execute(s):
print('{} - {}'.format(row.cookie_name, row.inv_cost))
```

在使用布尔运算符时,`&, |, 和 ~`分别表示`AND ,OR,NOT`. 使用时需要注意优先级. 比如当

可以通过conjunction函数来组织where条件之间的关系
```python
from sqlalchemy import and_, or_, not_
s = select([cookies]).where(
	and_(
	cookies.c.quantity > 23,
	cookies.c.unit_cost < 0.40
	)
)

for row in connection.execute(s):
	print(row.cookie_name)
```

### update
```python
from sqlalchemy import update
u = update(cookies).where(cookies.c.cookie_name == "chocolate chip")
u = u.values(quantity=(cookies.c.quantity + 120))
result = connection.execute(u)
print(result.rowcount)
s = select([cookies]).where(cookies.c.cookie_name == "chocolate chip")
result = connection.execute(s).first()
for key in result.keys():
	print('{:>20}: {}'.format(key, result[key]))
```

### delete
```python
from sqlalchemy import delete
u = delete(cookies).where(cookies.c.cookie_name == "dark chocolate chip")
result = connection.execute(u)
print(result.rowcount)

s = select([cookies]).where(cookies.c.cookie_name == "dark chocolate chip")
result = connection.execute(s).fetchall()
print(len(result))
```

### join
```python
columns = [orders.c.order_id, users.c.username, users.c.phone,
		cookies.c.cookie_name, line_items.c.quantity,
		line_items.c.extended_cost]

cookiemon_orders = select(columns)
cookiemon_orders = cookiemon_orders.select_from(orders.join(users).join(
		line_items).join(cookies)).where(users.c.username =='cookiemon')		#join语句自动将主键和外键进行了关联

result = connection.execute(cookiemon_orders).fetchall()
for row in result:
	print(row)
```

上述语句相当于:
```sql
SELECT orders.order_id, users.username, users.phone, cookies.cookie_name,
line_items.quantity, line_items.extended_cost FROM users JOIN orders ON
users.user_id = orders.user_id JOIN line_items ON orders.order_id =
line_items.order_id JOIN cookies ON cookies.cookie_id = line_items.cookie_id
WHERE users.username = :username_1
```

### alias
比如有张表:
```python
employee_table = Table(
	'employee', metadata,
	Column('id', Integer, primary_key=True),
	Column('manager', None, ForeignKey('employee.id')),
	Column('name', String(255)))
```

如果你想执行下面的sql语句:
```sql
SELECT employee.name
FROM employee, employee AS manager
WHERE employee.manager_id = manager.id
AND manager.name = 'Fred'
```

你可以这么写:
```python
manager = employee_table.alias('mgr')
stmt = select([employee_table.c.name],
	and_(employee_table.c.manager_id==manager.c.id,
	manager.c.name=='Fred'))

print(stmt)

#输出
SELECT employee.name FROM employee, employee AS mgr WHERE employee.manager_id = mgr.id AND mgr.name = ?
```

### group
```python
columns = [users.c.username, func.count(orders.c.order_id)]
all_orders = select(columns)
all_orders = all_orders.select_from(users.outerjoin(orders))
all_orders = all_orders.group_by(users.c.username)
result = connection.execute(all_orders).fetchall()

for row in result:
	print(row)
```

### 原生查询
```python
result = connection.execute("select * from orders").fetchall()
print(result)

from sqlalchemy import text
stmt = select([users]).where(text("username='cookiemon'"))	#where子句使用原生的sql语句
print(connection.execute(stmt).fetchall())
```