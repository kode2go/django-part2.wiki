# Introduction

An object-relational mapper (ORM) makes it easy for developers to be productive by reducing the need for extensive knowledge of relational databases. ORMs can remove details from database access and replace a query with a chain of a method call, simplifying the process of working with strings of code. 

Gaining an understanding of the ORM in the Django QuerySet can strengthen your skills and help you be a better developer. Django ORM is a powerful abstraction that lets you store and retrieve data from the database without writing sql queries yourself.

In today’s tutorial, we will create a basic example of an app with an ORM. The app will consist of models and your Django shell, and we will use it to perform queries in the QuerySet. Following along with this tutorial can help you understand the material and prepare you for a San Francisco data class or elsewhere.

# Using The Shell

If you have experience using the Python shell, you should be able to easily use the Django shell. Keep in mind that the Django shell loads your project’s specific parameters and settings that only work in the framework, which allows you to work with your project instead of around it. It also allows you to work with the settings module inside your project.

# Shell Model Query

A django queryset is like its name says, basically a collection of (sql) queries .Queryset is a list of objects of a given model and the queryset allow us to read the data from the database,filter it and order it.

First let us enter the Django shell by stopping the server and typing the following in the console:

`python manage.py shell`

![image](https://user-images.githubusercontent.com/29664888/157672611-6c6db6fe-4637-434a-bda7-91e5d59e98bd.png)

Next we need to import the models we want to work with:

```python
from accounts.models import *
```

Next, let us investigate what data we have stored already by looking at the customer class. First let us define it:

`customers = Customer.objects.all()`

And let us view all the contents in the class by typing out `customers` in the console:

![image](https://user-images.githubusercontent.com/29664888/157673913-e82597cb-5c18-4635-9ad4-a06dfbccbb84.png)

And you should see all 3 of the customers that we added as a Queryset variable type similar to a dictionary data type.

So what can we do with this data, well let us have a look at the methods we can access by doing the following:

`print(dir(customers))`

![image](https://user-images.githubusercontent.com/29664888/157674514-aeca81e1-e785-490a-ac86-c0f3b3558b53.png)

So you can see we have a lot of options. We can access, updated, and delete the fields `name`, `email`, `phone`, and `date_created`. We can also `delete` objects or `save` ones if we create a new one or update one. We can go one further have a 
look at more features with:

`print(dir(Customer.objects))`

![image](https://user-images.githubusercontent.com/29664888/157676774-add7c8e3-54b1-4942-a045-5cb38eeeabda.png)

We have more options now like get the `first`, `last` object or `order_by` ascending or descending and also a `filter` option.

To analyze the how the `Customer` class was created you can do the following:
```
>>> Customer.objects.__dict__
{'_constructor_args': ((), {}), 'creation_counter': 12, 'model': <class 'accounts.models.Customer'>, 'name': 'objects', '_db': None, '_hints': {}, 'auto_created': True}
>>>
```

Let us start trying some of these out:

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

A very useful reference on the Django website for all query sets:

https://docs.djangoproject.com/en/3.1/ref/models/querysets/

Summary of query sets to the database:

`variable = ModelName.ModelObjAtt.Method`

`queryset = Customer.objects.all() -> .get() .filter() .exclude()`

