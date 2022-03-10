# Setup The Customer Database - Using Django Models

So this the next part to the Django framework, namely the models part which is the link between the website and the database.

1. Go to `accounts/models.py` and add update the file with the following two Classes and one extra import:

```python

from django.db import models
from django.contrib import admin

# Create your models here.
class Customer(models.Model):
	name = models.CharField(max_length=200, null=True)
	phone = models.CharField(max_length=200, null=True)
	email = models.CharField(max_length=200, null=True)
	date_created = models.DateTimeField(auto_now_add=True, null=True)

	def __str__(self):
		return self.name

class CustomerAdmin(admin.ModelAdmin):
	list_display = ('name', 'phone', 'date_created')

```

2. Now go to `accounts/admin.py` and update the file with:

```python
from .models import *

admin.site.register(Customer, CustomerAdmin)
```

3. Now run:

`python manage.py makemigrations`

Then

`python manage.py migrate`

> Now check the /admin page and see if you have the `Customer` table created.

4. We can add now add a `Products` and an `Order` class `Customer` class:

```python
class Product(models.Model):

	CATEGORY = (
	('Indoor','Indoor'),
	('Outdoor','Outdoor'),
	)
	name = models.CharField(max_length=200, null=True)
	price = models.FloatField(null=True)
	category = models.CharField(max_length=200, null=True,choices=CATEGORY)
        description = models.CharField(max_length=200, null=True, blank=True)
	date_created = models.DateTimeField(auto_now_add=True, null=True)

	def __str__(self):
		return self.name


class Order(models.Model):
	#customer
	#product
	STATUS = (
		('Pending','Pending'),
		('Out for delivery','Out for delivery'),
		('Delivered','Delivered'),
		)
	
	date_created = models.DateTimeField(auto_now_add=True, null=True)
	status = models.CharField(max_length=200, null=True,choices=STATUS)


```

5. Now go to `accounts/admin.py` and update the file with:

```python
admin.site.register(Product)
admin.site.register(Order)
```

6. Now run:

`python manage.py makemigrations`

Then

`python manage.py migrate`

> Now check the /admin page and see if you have the `Products` and `Order` tables have been created.


***

Now we are going to add a tag class and link products with customers and order. This is related to 1-1 and many-many relationships.

1. Setup the `Tag` class. 

1.1: Under the `Customer` class add

```python

class Tag(models.Model):
	name = models.CharField(max_length=200, null=True)
	def __str__(self):
		return self.name

```
1.2: In accounts/admin.py add :

`admin.site.register(Tag)`

1.3: In the `Products` class add this under `date_created` field:

`tags = models.ManyToManyField(Tag)`

2. In the `Order` class add these two lines to the top of the class:

```python
customer = models.ForeignKey(Customer, null=True, on_delete=models.SET_NULL)
product = models.ForeignKey(Product, null=True, on_delete=models.SET_NULL)
```

3. Run `makemigrations` and `migrate`

4. In the `admin` panel add the following:


- In `Customer` add some names like peter piper and john doe and add some tags, outdoor, kitchen, sport

- In `Products`, add 

    - grill, 200, outdoor, and ctrl select kitchen and outdoor.

    - dishes, 50, indoor, kitchen

    - ball, 30, outdoor, sport

- Now add an order:

    - Customer -> PP -> Ball -> Pending

    - Customer -> PP -> Grill -> Pending

    - Customer -> JD -> Dishes -> Pending
```