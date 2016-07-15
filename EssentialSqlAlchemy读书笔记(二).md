## Schema和Type


### Type
SqlAlchemy有四种类型:
- Generic: 在`sqlalchemy.types`模块中

	![generic-type-presentation](attachment/img/2/generic-type-representation.png)

- SQL standard: 也在`sqlalchemy.types`模块中, 以全部大写字母表示
- Vendor specific: 放在 `sqlalchemy.dialects`模块下
- User defined

### Metadata
sqlalchemy中的metadata指的是数据结构

### Table和Column
```python
from datetime import datetime
from sqlalchemy import DateTime
users = Table('users', metadata,
	Column('user_id', Integer(), primary_key=True),
	Column('username', String(15), nullable=False, unique=True),
	Column('email_address', String(255), nullable=False),
	Column('phone', String(20), nullable=False),
	Column('password', String(25), nullable=False),
	Column('created_on', DateTime(), default=datetime.now),
	Column('updated_on', DateTime(), default=datetime.now, onupdate=datetime.now)
)
```

### Keys和Constraints
```python
from sqlalchemy import PrimaryKeyConstraint, UniqueConstraint, CheckConstraint
PrimaryKeyConstraint('user_id', name='user_pk')
UniqueConstraint('username', name='uix_username')
CheckConstraint('unit_cost >= 0.00', name='unit_cost_positive')
```

### Index
```python
from sqlalchemy import Index
Index('ix_cookies_cookie_name', 'cookie_name')
```

### 示例
```pyton
from datetime import datetime
from sqlalchemy import (MetaData, Table, Column, Integer, Numeric, String,
DateTime, ForeignKey, create_engine)

metadata = MetaData()
cookies = Table('cookies', metadata,
Column('cookie_id', Integer(), primary_key=True),
Column('cookie_name', String(50), index=True),
Column('cookie_recipe_url', String(255)),
Column('cookie_sku', String(55)),
Column('quantity', Integer()),
Column('unit_cost', Numeric(12, 2))
)

users = Table('users', metadata,
Column('user_id', Integer(), primary_key=True),
Column('customer_number', Integer(), autoincrement=True),
Column('username', String(15), nullable=False, unique=True),
Column('email_address', String(255), nullable=False),
Column('phone', String(20), nullable=False),
Column('password', String(25), nullable=False),
Column('created_on', DateTime(), default=datetime.now),
Column('updated_on', DateTime(), default=datetime.now, onupdate=datetime.now)
)

orders = Table('orders', metadata,
Column('order_id', Integer(), primary_key=True),
Column('user_id', ForeignKey('users.user_id'))
)

line_items = Table('line_items', metadata,
Column('line_items_id', Integer(), primary_key=True),
Column('order_id', ForeignKey('orders.order_id')),
Column('cookie_id', ForeignKey('cookies.cookie_id')),
Column('quantity', Integer()),
Column('extended_cost', Numeric(12, 2))
)

engine = create_engine('sqlite:///:memory:')
metadata.create_all(engine)
```
