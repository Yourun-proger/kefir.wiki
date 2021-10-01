Welcome to the kefir docs!

this time docs for kefir. Soon on the RTD

## `Kefir` class
### Atributtes
- *session* - object of your SQLAlchemy session. Can be a flask-sqlalchemy or pure alchemy session.
- *objects* - dict, where key is tablename and value - class, that represent a model.
- *rels* - dict, where key is tablename and value - list of tablenames related with this table and where this table is main in relations.
- *shorcuts* - dict, where key is tablename and value - string, another name for screening in dict.
- *ignore* - list of tables for ignoring.
### Methods
- *dump* - function for dump your model or object to dict.