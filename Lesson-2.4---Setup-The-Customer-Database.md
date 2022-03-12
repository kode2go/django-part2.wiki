# Setup The Customer Database - Using Django Models

So this the next part to the Django framework, namely the models part which is the link between the website and the database.

Go to `accounts/models.py` and update the file with the following two Classes and one extra import:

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

![image](https://user-images.githubusercontent.com/29664888/157625060-52f31a81-bae5-4931-b904-9c8f48e78031.png)


Now go to `accounts/admin.py` and update the file with:

```python
from .models import *

admin.site.register(Customer, CustomerAdmin)
```

![image](https://user-images.githubusercontent.com/29664888/157625184-5084eb73-9005-4912-82e4-3096d3e7e2d7.png)


Now stop your server and do:

`python manage.py makemigrations`

Then

`python manage.py migrate`

Like the following:

![image](https://user-images.githubusercontent.com/29664888/157626124-c8ecedab-788c-4473-8390-3c316e5fe49f.png)

And then run your server again.

Now let us go to the admin page `http://localhost:8000/admin` and enter the login details to see:

![image](https://user-images.githubusercontent.com/29664888/157626429-ffd02001-11d5-46e6-b93b-ee0d74d1ce8b.png)

We just added the `Customers` class which allows us to add new customers to our website:

![image](https://user-images.githubusercontent.com/29664888/157626574-2c69cdf6-c5d2-4d9f-b5c5-fa636ae1029d.png)

Can you see the same fields we added in the `models.py` file is here now as well: `Name`, `Phone`, `Email`.

Let us add some more classes so we can add products and orders, add the following at the end of the `models.py` file:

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

![image](https://user-images.githubusercontent.com/29664888/157629182-7476201c-805e-4fc4-83a4-1b4785ffb6fc.png)


Now go to `accounts/admin.py` and update the file with:

```python
admin.site.register(Product)
admin.site.register(Order)
```

![image](https://user-images.githubusercontent.com/29664888/157629267-7760de2d-a92b-43cb-b8ca-449761f80b00.png)


Now run:

`python manage.py makemigrations`

Then

`python manage.py migrate`

Then run the server again:

![image](https://user-images.githubusercontent.com/29664888/157629508-51dd1e74-ce0c-4a06-8df7-1df3e50a8a6a.png)


> Now check the /admin page and see if you have the `Products` and `Order` tables have been created.

![image](https://user-images.githubusercontent.com/29664888/157629600-bb764432-3b92-470b-9ebb-260838cffa05.png)

Adding a new order:

![image](https://user-images.githubusercontent.com/29664888/157629667-ac5e56a0-7715-4a65-96ad-487f4d5ec4e1.png)

Adding a new product:
![image](https://user-images.githubusercontent.com/29664888/157629707-be143ada-7994-4da0-ba65-59c547bdffeb.png)

***

Now we are going to add a tag class and link products with customers and order. This is related to 1-1 and many-many relationships.

Setup the `Tag` class. 

Below the `Customer` class add

```python

class Tag(models.Model):
	name = models.CharField(max_length=200, null=True)
	def __str__(self):
		return self.name

```

![image](https://user-images.githubusercontent.com/29664888/157629997-98a4b656-38f1-4aa1-93d1-849abd970722.png)


In accounts/admin.py add :

`admin.site.register(Tag)`

![image](https://user-images.githubusercontent.com/29664888/157630015-9ad76ea1-39e7-4bf7-8161-29838c24a9c4.png)

In the `Products` class add this under `date_created` field:

`tags = models.ManyToManyField(Tag)`

![image](https://user-images.githubusercontent.com/29664888/157633065-f95bc022-7fb7-46df-835e-e8929af76f60.png)


> When typing out code you may get a red cross on the side saying there is an unindent issue, just highlight that line, go to `Source` tab
and select `Fix indention` to resolve:

![image](https://user-images.githubusercontent.com/29664888/157632957-95af171f-340c-4496-a03d-a36766a8d8e5.png)


In the `Order` class add these two lines to the top of the class:

```python
customer = models.ForeignKey(Customer, null=True, on_delete=models.SET_NULL)
product = models.ForeignKey(Product, null=True, on_delete=models.SET_NULL)
```

![image](https://user-images.githubusercontent.com/29664888/157633182-f17543f4-a4cf-4f4d-9ed6-90c8a204da45.png)

Stop the server, run `makemigrations` and `migrate`

![image](https://user-images.githubusercontent.com/29664888/157633531-2b7d2e1c-e65f-48c9-9903-fac0f4418693.png)


Run the server again and to the admin page and add the following:

![image](https://user-images.githubusercontent.com/29664888/157633938-e53be888-f892-44ae-800b-5c3fea603401.png)

- In `Customer` add some customers like like Jack Frost, Tony Stark, Pepper Pots with random details:

![image](https://user-images.githubusercontent.com/29664888/157634241-f2af4f7b-66fb-4f8e-8645-0845b911c4a3.png)

- Add some `tags` like outdoor, kitchen, sport:

![image](https://user-images.githubusercontent.com/29664888/157634468-3a8ea612-522d-478b-9df4-cc9d3b4aa55a.png)

- In `Products`, add 

    - grill, 200, outdoor and kitchen

    - dishes, 50, indoor, kitchen

    - ball, 30, outdoor, sport

![image](https://user-images.githubusercontent.com/29664888/157634736-4ca2be51-b25d-4bd9-9fe0-2fff18964dcf.png)


- Now add an order:

    - Customer -> Jack Frost -> Ball -> Pending

    - Customer -> Jack Frost -> Grill -> Pending

    - Customer -> Tony Stark -> Dishes -> Pending

![image](https://user-images.githubusercontent.com/29664888/157635063-991e04a6-f707-4a8b-81e5-b9582ebddc13.png)


***
This is the end of the first section of the course! On to the next [lesson](https://github.com/kode2go/django-part2/wiki/Lesson-2.5---Accessing-the-Database-with-Django-Shell)