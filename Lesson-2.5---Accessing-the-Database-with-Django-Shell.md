# Shell Model Query

Query sets to the database:

https://docs.djangoproject.com/en/3.1/ref/models/querysets/

`variable = ModelName.ModelObjAtt.Method`

`queryset = Customer.objects.all() -> .get() .filter() .exclude()`

1. go to the command line and run `python manage.py shell`

Need an import:

```python
from accounts.models import *
```

`customers = Customer.objects.all()`

- returns a dictionary of objects

- show all methods for this model:

```
>>> dir(Customer)
['DoesNotExist', 'MultipleObjectsReturned', '__class__', '__delattr__', '__dict__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattribute__', '__getstate__', '__gt__', '__hash__', '__init__', '__init_subclass__', '__le__', '__lt__', '__module__', '__ne__', '__new__', '__reduce__', '__reduce_ex__', '__repr__', '__setattr__', '__setstate__', '__sizeof__', '__str__', '__subclasshook__', '__weakref__', '_check_column_name_clashes', '_check_constraints', '_check_default_pk', '_check_field_name_clashes', '_check_fields', '_check_id_field', '_check_index_together', '_check_indexes', '_check_local_fields', '_check_long_column_names', '_check_m2m_through_same_relationship', '_check_managers', '_check_model', '_check_model_name_db_lookup_clashes', '_check_ordering', '_check_property_name_related_field_accessor_clashes', '_check_single_primary_key', '_check_swappable', '_check_unique_together', '_do_insert', '_do_update', '_get_FIELD_display', '_get_expr_references', '_get_next_or_previous_by_FIELD', '_get_next_or_previous_in_order', '_get_pk_val', '_get_unique_checks', '_meta', '_perform_date_checks', '_perform_unique_checks', '_prepare_related_fields_for_save', '_save_parents', '_save_table', '_set_pk_val', 'check', 'clean', 'clean_fields', 'date_created', 'date_error_message', 'delete', 'email', 'from_db', 'full_clean', 'get_deferred_fields', 'id', 'name', 'objects', 'order_set', 'phone', 'pk', 'prepare_database_save', 'refresh_from_db', 'save', 'save_base', 'serializable_value', 'unique_error_message', 'validate_unique']
>>>
```
- note the child `order_set`, and the fields: `name, email, phone, date_created`

- See in further depth the objects method, see `all, first, :

```
>>> dir(Customer.objects)
['__class__', '__class_getitem__', '__delattr__', '__dict__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattribute__', '__gt__', '__hash__', '__init__', '__init_subclass__', '__le__', '__lt__', '__module__', '__ne__', '__new__', '__reduce__', '__reduce_ex__', '__repr__', '__setattr__', '__sizeof__', '__slotnames__', '__str__', '__subclasshook__', '__weakref__', '_constructor_args', '_db', '_get_queryset_methods', '_hints', '_insert', '_queryset_class', '_set_creation_counter', '_update', 'aggregate', 'alias', 'all', 'annotate', 'auto_created', 'bulk_create', 'bulk_update', 'check', 'complex_filter', 'contribute_to_class', 'count', 'create', 'creation_counter', 'dates', 'datetimes', 'db', 'db_manager', 'deconstruct', 'defer', 'difference', 'distinct', 'earliest', 'exclude', 'exists', 'explain', 'extra', 'filter', 'first', 'from_queryset', 'get', 'get_or_create', 'get_queryset', 'in_bulk', 'intersection', 'iterator', 'last', 'latest', 'model', 'name', 'none', 'only', 'order_by', 'prefetch_related', 'raw', 'reverse', 'select_for_update', 'select_related', 'union', 'update', 'update_or_create', 'use_in_migrations', 'using', 'values', 'values_list']
>>>

>>> Customer.objects.__dict__
{'_constructor_args': ((), {}), 'creation_counter': 12, 'model': <class 'accounts.models.Customer'>, 'name': 'objects', '_db': None, '_hints': {}, 'auto_created': True}
>>>
```

- Analyze the dict:

```
>>> Customer.__dict__
mappingproxy({'__module__': 'accounts.models', '__str__': <function Customer.__str__ at 0x0000025B307C7EA0>, '__doc__': 'Customer(id, name, phone, email, date_created)', '_meta': <Options for Customer>, 'DoesNotExist': <class 'accounts.models.Customer.DoesNotExist'>, 'MultipleObjectsReturned': <class 'accounts.models.Customer.MultipleObjectsReturned'>, 'name': <django.db.models.query_utils.DeferredAttribute object at 0x0000025B307D1C18>, 'phone': <django.db.models.query_utils.DeferredAttribute object at 0x0000025B307D1C50>, 'email': <django.db.models.query_utils.DeferredAttribute object at 0x0000025B307D1C88>, 'date_created': <django.db.models.query_utils.DeferredAttribute object at 0x0000025B307D1CC0>, 'id': <django.db.models.query_utils.DeferredAttribute object at 0x0000025B307D1DD8>, 'objects': <django.db.models.manager.ManagerDescriptor object at 0x0000025B307D1E48>, 'order_set': <django.db.models.fields.related_descriptors.ReverseManyToOneDescriptor object at 0x0000025B307E8400>})
>>>
```

2. Now to show the first customer.

`print(customers.first())`

3. To get specifc customer you must use .get method

`customer2 = Customer.objects.get(name="Peter Piper")`
- `print(customer2)`
- `print(customer2.name)`
- `print(customer2.email)`
- `print(customer2.id)`

4. Now the issues comes if there are multiple peter pipers in the DB, this only returns one return at a time.

so you an use :

`customer2 = Customer.objects.get(id=2)`

5. Now query only peters orders, we can use filters, or query downards...using a "related query set".

```
Parent:
Customer(name, phone, email, date_created)

Child:
Order(customer(),product, date_created, status)
```
5.1 Top Down
RELATED SET EXAMPLE



```python
class ParentModel(models.Model):

        name = models.CharField(max_length=200, null=True)

class ChildModel(models.Model):

	parent = models.ForeignKey(ParentModel)

	name = models.CharField(max_length=200, null=True)

```

`parent = ParentModel.objects.first()`

#Returns all child models related to parent

# !!! note that with ChildModel we made all lower case and then _set afterwards to get them

`parent.childmodel_set.all()`

So the customer/person is the Parent, and the order is the child...

`customer2_orders = customer2.order_set.all()`

```
>>> customer2_orders = customer2.order_set.all()
>>> customer2_orders
<QuerySet [<Order: Order object (1)>, <Order: Order object (2)>]>
>>> customer2_orders.first()
<Order: Order object (1)>
>>> customer2_orders.first().product
<Product: Chicken>
>>>
```
Parent:
Customer(name, phone, email, date_created)

Child:
Order(customer(),product, date_created, status) 

5.2: Bottom Up (Child to Parent)

`order = Order.objects.first()`

`print(order.customer.name)`

Peter Piper

```
>>> orders = Order.objects.first()
>>> orders.product
<Product: Chicken>
>>> orders.name
Traceback (most recent call last):
  File "<console>", line 1, in <module>
AttributeError: 'Order' object has no attribute 'name'
>>> orders.customer.name
'Peter Piper'
>>>

```

6. Now lets do a filter:

#(8)***Returns products from products table with value of "Out Door" in category attribute

`products = Product.objects.filter(category="Outdoor")`

Try, just shows all products...like .all

`products = Product.objects.filter()`

`print(products)`

Can chain the filter like:

`products = Product.objects.filter(category="Outdoor", name="John Doe")`

??? not sure how you can use john doe ???

```
>>> products = Product.objects.filter(category="Indoor",name="Chicken")
>>> products
<QuerySet [<Product: Chicken>]>
>>>
```

7. Now sort data - products

`leastToGreatest = Product.objects.all().order_by('id') `

and reverse:

`greatestToLeast = Product.objects.all().order_by('-id') `

8. Now the many to many

`products = Product.objects.filter(tags__name="Sports")`

Note below, the unique tag that was created was only sport - see its case and letter sensitive
```
>>> products = Product.objects.filter(tags__name="Sports")
>>> products = Product.objects.filter(tags__name="sports")
>>> products
<QuerySet []>
>>> products = Product.objects.filter(tags__name="sport")
>>> products
<QuerySet [<Product: Ball>]>
>>>
```

