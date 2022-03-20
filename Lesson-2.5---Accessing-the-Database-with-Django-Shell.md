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

```
print(dir(Customer.objects))
```

![image](https://user-images.githubusercontent.com/29664888/157676774-add7c8e3-54b1-4942-a045-5cb38eeeabda.png)

You may not have objects defined. 
Then go to `.models`:

```
print(dir(Customer.models))
```

We have more options now like get the `first`, `last` object or `order_by` ascending or descending and also a `filter` option.

To analyze the how the `Customer` class was created you can do the following:
```
>>> Customer.objects.__dict__
{'_constructor_args': ((), {}), 'creation_counter': 12, 'model': <class 'accounts.models.Customer'>, 'name': 'objects', '_db': None, '_hints': {}, 'auto_created': True}
>>>
```

Let us start trying some of these out:

Now to show the first customer.

`print(customers.first())`

To get specific customer with a name you must use `.get` method and then to access their info:

`jack_frost = customers.get(name="Jack Frost")`
`jack_frost.phone`
`jack_frost.name`
`jack_frost.email`
`jack_frost.date_created`

![image](https://user-images.githubusercontent.com/29664888/157684162-0f1234e2-29c9-42ec-9710-ea870477889b.png)

To show all the info for the first customer:

`jack_frost.__dict__`

![image](https://user-images.githubusercontent.com/29664888/157695145-c77411da-64e9-4aa4-81fc-5f71b44e0334.png)


Now the issues comes if there are customers with the same name you can distinguish them in various ways, one way would be to use the `jack_frost.id` field as those are unique.

Now how do we query only "Jack Frosts" orders? We can use filters, or query downwards using a "related query set".

Let us first understand the structure, let us say we have something called a parent class called `Customer` and then we have a child class called `Orders` that inherits from the `Customer` class:

```
Parent:
Customer(name, phone, email, date_created)

Child:
Order(customer(),product, date_created, status)
```
This is known as a top down approach or related set example:

```python
class ParentModel(models.Model):

        name = models.CharField(max_length=200, null=True)

class ChildModel(models.Model):

	parent = models.ForeignKey(ParentModel)

	name = models.CharField(max_length=200, null=True)
```

`parent = ParentModel.objects.first()`

#Returns all child models related to parent

# note that with ChildModel we made all lower case and then _set afterwards to get them

`parent_child_info = parent.childmodel_set.all()`

So the customer/person is the Parent, and the order is the child.

So let us know try to get the orders for the first customer, and their first order and its product:

`customer_first = customers.first()`

`customer_first_orders = customer_first.order_set.all()`

`customer_first_orders.first().product`

![image](https://user-images.githubusercontent.com/29664888/157687974-2aae6d56-0c76-4fa5-8c68-dff23ac935b3.png)

We can also access it from the bottom up approach, as in from the child itself.

Let us first get all the orders:

`orders_first = Order.objects.first()`

`orders_first.customer.name`

![image](https://user-images.githubusercontent.com/29664888/157688508-95fc0e2d-8058-486a-a365-9af44711250a.png)

Now lets do a filter, for example we only want products in the category of `Outdoor`:

`products_outdoor = Product.objects.filter(category="Outdoor")`

`products_outdoor`

![image](https://user-images.githubusercontent.com/29664888/157688793-a351c862-ed59-4581-a1ee-324c9cfad1b2.png)

You can also chain the filter like:

`products_outdoor_jack__frost = Product.objects.filter(category="Outdoor", name="Jack Frost")`

![image](https://user-images.githubusercontent.com/29664888/157689308-9c65a011-4d99-4bbd-9647-aedaab0f1796.png)

We can also sort products:

`leastToGreatest = Product.objects.all().order_by('id') 

and reverse:

`gtToSm= Product.objects.all().order_by('-id') `

![image](https://user-images.githubusercontent.com/29664888/157689966-53f04340-50ba-41bb-84de-fdf9a19831e3.png)

Lastly we can filter tags, using a many-to-many relation (note the __ between tag and name_:

`product_tag__kitchen = Product.objects.filter(tags__name="Kitchen")`

`product_tag__kitchen`

![image](https://user-images.githubusercontent.com/29664888/157690804-3523f7fe-abc2-4c7d-a27f-29ec4afa7d34.png)

Another way to check if a variable contains a string is to do the following:

```
customer_contains = customers.filter(name__contains="Tony")
customer_contains
```

![image](https://user-images.githubusercontent.com/29664888/157693929-ff8af46b-a549-47a8-857d-c32def53c3d1.png)


Now what if we want to update the phone number of one of the customers, we would do it in the following way:

```
cust_first.phone
cust_first = customers.first()
cust_first = "999-777-111"
cust_first.save()
cust_first.phone
```

![image](https://user-images.githubusercontent.com/29664888/157693318-69a27e57-e0ee-41be-8755-41ee3a7ad7d7.png)


A very useful reference on the Django website for all query sets:

https://docs.djangoproject.com/en/3.1/ref/models/querysets/

Summary of query sets to the database:

`variable = ModelName.ModelObjAtt.Method`

`queryset = Customer.objects.all() -> .get() .filter() .exclude()`

# What we need for our site

So in practice, the shell is used to get a hands-on feel of what is happening on your database and to try out querysets. 
Now what do we need it for? If you look at our pages we created we need to fill in some information, like `orders`, `customers`, `total orders`, `orders delivered`, and `orders pending`. So how do we get that. Remember that these querysets we will be putting in our `views.py` file. 

So to get `orders`, `customers`, and `products` should be straight forward we have done similar things above already:

```python
orders = Order.objects.all()
customers = Customer.objects.all()
products = Product.objects.all()
```

![image](https://user-images.githubusercontent.com/29664888/157808522-c9f5ee6a-ff9b-4ed3-af55-42798d2f23af.png)

What about `total orders`, `orders delivered`, and `orders pending`. Here we can use some built in features and filters. Now for `total orders` we know this is just the sum of all the orders so we can do this:

```python
total_orders = orders.count()
```

![image](https://user-images.githubusercontent.com/29664888/157809271-c137fe11-bf32-4884-8fcf-e629e4abc117.png)


And for `orders delivered` and `orders pending` we will need to sum those too on the condition of when it is delivered or pending so we will use filters:

```python
delivered = orders.filter(status='Delivered').count()
pending = orders.filter(status='Pending').count()
```

![image](https://user-images.githubusercontent.com/29664888/157809290-44894685-4a34-401c-b02e-7bc0189c5c57.png)


Makes sense right? So in the next lesson we will be put everything together! Check out the next [lesson](https://github.com/kode2go/django-part2/wiki/Lesson-2.6---Sending-Data-to-HTML).




