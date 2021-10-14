Welcome to the kefir docs!

this time docs for kefir. Soon on the RTD
# How to work with this
1. Install kefir
2. Import `Kefir` class
3. Create `Kefir` object (if you want to dump SQLAlchemy model, init this with params). Please done name ***kef*** for this object!
4. Use `dump` function where argument is your object / list of objects or models / list of models
## Example 1
```py
from kefir import Kefir
kef = Kefir()
class A:
    def __init__(self, arg1, a):
        self.arg1 = arg1
class B:
    def __init__(self, arg1, a):
        self.arg1 = arg1
        self.a = a
a = A('kefir is not bad!')
b = B('so true', a)
dumped_a = kef.dump(a) # {'arg1': 'kefir is not bad!'}
dumped_b = kef.dumP(b) # {'arg1': 'so true', 'a': {'arg1': 'kefir is not bad!'}}
```
## Example 2
```py
from my_models import db, User
from kefir import Kefir
kef = Kefir(session=db.session, objects={'users':User}, rels={'users':['orders']})
user = User.query.get(1)
dumped_user = kef.dump(user)
"""
dumped_user - 
{
    'id': 42,
    'nickname': 'kefir_fun',
    'mail':'kefir@fun.mars',
    'orders': [
                  {
                     'id':993,
                     'title' 'empty box'
                  },
                  {
                     'id':1234,
                     'title': 'another empty box'
                  }
              ]
}
"""
```
# API
## `Kefir` class
### Atributtes
- *session* - object of your SQLAlchemy session. Can be a flask-sqlalchemy or pure alchemy session.
- *objects* - dict, where key is tablename and value - class, that represent a model.
- *rels* - dict, where key is tablename and value - list of tablenames related with this table and where this table is main in relations.
- *shorcuts* - dict, where key is tablename and value - string, another name for screening in dict.
- *ignore* - list of tables for ignoring.
### Methods
- *dump* - function for dump your model or object to dict.