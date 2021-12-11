Welcome to the kefir docs!

This time docs for kefir. May be soon on the RTD...
# What is it?
***Kefir*** - new library for convert complex/SQLAlchemy object to python dict. It's easy to learn and setup.
# I want to get it now!
for installing follow this commands:

## Clone the kefir repo 

`git clone https://github.com/Yourun-proger/kefir.git`

This command just copy my repo to your project folder for installing kefir. Also you can upload a archive and continue work on plan
## Create and activate virtual env

```bash
python -m venv env
env\Scripts\activate
```

*NOTE*: On Unix-based OS use `. env/bin/activate`

## Go to kefir directory

`cd kefir`

## Install package

`pip install -e .`

So far, there is no kefir on [PyPI](https://pypi.org/), so you need to install it in *editable* mode using the -e option, which installs my module into your virtual environment through its `setup.py` file
## Thanks for download)
Im glad what you installed my kefir
# How to work with this?
1. Import `Kefir` class from kefir
2. Create `Kefir` object. Please give a name ***kef*** for this object! (really don’t give another name, please)
3. Use `dump` function where argument is your object.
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
dumped_b = kef.dump(b) # {'arg1': 'so true', 'a': {'arg1': 'kefir is not bad!'}}
```
# Dumping SQLAlchemy models
The fact that kefir is like that is certainly cool, but more often you need to serialize SQLAlchemy models. It's easy.
See this example:
```py
from my_models import User
from kefir import Kefir
kef = Kefir()
user = User.query.get(1) # User(id=42, nickname='kefir_fun', mail='kefir@fun.mars')
dumped_user = kef.dump(user)
```
`dumped_user` will be like this:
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
## NOTE
It works good with pure alchemy models and with `flask-sqlalchemy` models too
# Working with Flask view-functions
I really love Flask, so I made a special decorator - @dump_route, which converts the returned result to json. This can be useful for building APIs.
Look at this example of using, what i copy-pasted from docstring 😏:
```py
from my_models import User
kef = Kefir()
app = Flask(...)
@app.route('/users/<int:user_id>')
@kef.dump_route
def user_view(user_id):
    return User.query.get(user_id)
```
What we see here? Function returns a raw model, but this decorator changes it and dump to json the model.
## WARNING
`@kef.dump_route` must be enter `@app.route` and view-function for correct work!
## That is, it needs to be prescribed everywhere for each view-functions separately?
Today, YES. I realized that this is inconvenient and stupid. Maybe I'll do something like `kef.use_app(app_instance)` that works for both Flask. This will probably not be expected soon. Closer to version 0.2
# Design aspects
## No typehints
Now this topic is quite popular and widely discussed. Most projects use them. I'm not going to do this because:
1. Silly mistakes with type annotations that hinder the development of the project. Sometimes it can be very, very difficult to fix.
2. Type-hints are needed to make it easier for any programmer to understand what's going on. There are no crazy abstractions and complex code in the code of my project. Sounds presumptuous, but look at the code for yourself. No annotations are needed here.

Conclusion, i have nothing against [PEP 484](https://www.python.org/dev/peps/pep-0484/) and its ideas in principle, they have a right to exist. But not here)
## No requirements
This project uses pure Python and no more. There is no sqlalchemy in the dependencies, since you may not need it. If you dump alchemy models, it is assumed that it is already installed. An exception is thrown if you forgot to install Flask, but you are using `@dump_route` decorator.
## OOP based
Why not just make an only dump function in the module, for example? It's easier! Initially (as you can see from the commits) I thought so too. 
Now I understand that it will be inconvenient. In the future, kefir will have several specials. parameters to intelligently configure it for something specific or to simplify some routine things. It is worth adding that you may need to have several differently customized Kefir objects. Also, inside the class, I can more conveniently hide various small operations using private methods. Finally, it’s more convenient to structure all my work and expand the capabilities of kefir when i work on `Kefir` class.