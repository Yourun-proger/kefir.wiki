Welcome to the kefir docs!

this time docs for kefir. Soon on the RTD...
# What is it?
***Kefir*** - new library for convert some complex/SQLAlchemy object to dict. It's easy to learn and setup
# I want to get it now!
for installing follow this commands:

1. Clone the kefir repo 

`git clone https://github.com/Yourun-proger/kefir.git`

2. Create and activate virtual env

```bash
python -m venv env
env\Scripts\activate
```

*NOTE*: On Unix-based OS use `source env\Scripts\activate`

3. Go to kefir directory

`cd kefir`

4. Install package

`pip install -e .`

5. You are the best! Thanks for download)
# How to work with this?
2. Import `Kefir` class
3. Create `Kefir` object (if you want to dump SQLAlchemy model, create this [with params](https://github.com/Yourun-proger/kefir/wiki/Docs#attributes)). 3.1 Please give a name ***kef*** for this object! (no, really don’t give another name)
4. Use `dump` function where argument is your object.
## Simple Example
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
## Example #2
```py
from my_models import db, User
from kefir import Kefir
kef = Kefir(session=db.session, objects={'users':User}, rels={'users':['orders']})
user = User.query.get(1)
dumped_user = kef.dump(user)
```
`dumped_user`:
```py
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
```
# Working with SQLAlchemy models

# Working with Flask view-functions
I really love Flask, so I made a special decorator - @dump_route, which converts the returned result to json. This can be useful for building APIs.
Look at this example of using, what i copy-paste from docstring:
```py
from my_models import User
kef = Kefir(...)
app = Flask(...)
@app.route('/users/<int:user_id>')
@kef.dump_route
def user_view(user_id):
    return User.query.get(user_id)
```
What we see here? Function returns a raw model, but this decorator changes it and dump to json the model.
## WARNING
`@kef.dump_route` must be entre `@app.route` and view-func for correct work!
## Questions
### Where FastApi?
I know what many of the developers love fast api and would like to have something similar. I'm working on it. Presumably it will be in 0.1.4 release. However, in this case, something like `use_flask=True` or` use_fastapi=True` in `Kefir` class will be needed for this decorator to work correctly ... There are a lot of parameters. You need to make the `set_config` method.
### That is, it needs to be prescribed everywhere for each view-functions separately?
Today, YES. I realized that this is inconvenient and stupid. Maybe I'll do something like `kef.use_app (app_instance)` that works for both Flask and Fast Api. This will probably not be expected soon. Closer to version 0.2
# API
## `Kefir` class
### Attributes
- *session* - object of your SQLAlchemy session. Can be a flask-sqlalchemy or **pure** SQLAlchemy session.
- *objects* - dict, where key is tablename and value - class, that represent a table.
- *rels* - dict, where key is tablename and value - list of tablenames related with this table and where this table is main in relations.
- *shorcuts* - dict, where key is tablename and value - string, another name for screening in dict.
- *ignore* - dict, where key is tablename and value - list of tablenames for ignoring.
### Methods
- *dump* - function for dump your model or object to dict, where arg is your model or object to dict.