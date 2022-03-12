# CRUD - Forms to Create, remove, update, delete

This is start of section 3 and tackled some more of advanced concepts.

So we know we can add items and create orders in the admin page but we want that same functionality on the site itself. This where we are going to create forms to do the same thing!

## Functionality

1. Create an html file called `order_form.html` with the following:

```html
{% extends 'accounts/main.html' %}

{% load static %}

{% block content %}

<form action="" method="POST">

{% csrf_token %}
	
<input type="submit" name="Submit">

</form>


{% endblock %}
```

2. Create a new view/function in `accounts/views.py` at the end of the file which is defined as:

```python
def createOrder(request):
    context = {}
    return render(request,'accounts/order_form.html',context)
```

3. Add a url pattern in `accounts/urls.py`:

```python
path('create_order/', views.createOrder, name='createOrder'),
```

![image](https://user-images.githubusercontent.com/29664888/158022002-31f856b2-d168-479e-9636-0548f1d2a780.png)


4. In `dashboard.html` update the `Create Order` button to:

```html
<a class="btn btn-primary  btn-sm btn-block" href="{% url 'createOrder' %}">Create Order</a>
```

![image](https://user-images.githubusercontent.com/29664888/158022023-417771cf-fea9-49f0-b40f-a85a4d77205c.png)

5. Run your server and check that the `Create Order` button works. 

![image](https://user-images.githubusercontent.com/63326895/127293041-a6c5fba7-1f45-4a6a-99a0-b87d20b8d9e0.png)

6. Create a file called `forms.py` and add the following:

```python
from django.forms import ModelForm
from .models import Order

class OrderForm(ModelForm):
	class Meta:
		model = Order
		fields = '__all__'
```

7. In views.py add the import: `from .forms import OrderForm` and add `redirect` next to `import render`:

![image](https://user-images.githubusercontent.com/29664888/158022329-bcb1427f-754c-477f-8c75-739d129797de.png)

and then update `createOrder` to handle how a form is used and saved:

```python

def createOrder(request):
    
    if request.method == 'POST':
        print('Printing POST:', request.POST)
        form = OrderForm(request.POST)
        if form.is_valid:
            form.save()
            return redirect('/accounts/')
            # will send us back to dashboard

    form = OrderForm

    context = {'form':form}
    return render(request,'accounts/order_form.html',context)
```

And also now update `order_form.html` by adding the template tag `{{form}}` just below `<form action="" method="POST">`:

![image](https://user-images.githubusercontent.com/29664888/158022970-76abfd2c-8384-4212-9f8e-0342e7af40a4.png)

8. Refresh your page and you should see:

![image](https://user-images.githubusercontent.com/63326895/127297465-3f07043f-3482-4e62-a868-1927a2609668.png)

9. Fill in the form and submit so you should see the following in your terminal:

![image](https://user-images.githubusercontent.com/29664888/158022060-bd33befe-6059-4c46-a941-fe6bdb7ab0ac.png)

![image](https://user-images.githubusercontent.com/29664888/158022276-d643dca1-5d5a-48b0-b1df-8c838d34e986.png)

You should see your `dashboard` status for `total orders` and `orders pending` updated. As well as the `order table`:

![image](https://user-images.githubusercontent.com/29664888/158022516-641215ab-56a6-457a-aebe-a375cdec4bf5.png)

10. Now we want to be able to update what we orders as well, so let us create another function called `updateOrder` at the end of `views.py`:

```python
def updateOrder(request, pk):

    order = Order.objects.get(id=pk)
    form = OrderForm(instance=order)

    if request.method == 'POST':
        form = OrderForm(request.POST, instance=order)
        if form.is_valid:
            form.save()
            return redirect('/accounts/')

    context = {'form':form}
    return render(request,'accounts/order_form.html', context)
```

11. As you noticed we need to get which order we want to update so we need a dynamic url. So go to `urls.py` and add:

```python
path('update_order/<str:pk>/', views.updateOrder, name='updateOrder'),
```

12. Then in `dashboard.html` update the `Update` button to:

```html
<td><a class="btn btn-sm btn-info" href="{% url 'updateOrder' order.id %}">Update</a></td>
```

This will automatically update the form which you can update.

So for example, let us update the first order:

![image](https://user-images.githubusercontent.com/29664888/158022805-428de14a-8a67-4e88-b444-8f47b722f4c3.png)

And changing it to delivered:

![image](https://user-images.githubusercontent.com/29664888/158022818-78509bf1-8f83-4b98-9d0e-ea72dcc0c16d.png)

Now it has changed on the dashboard:

![image](https://user-images.githubusercontent.com/29664888/158022839-b1d8778a-0581-4f0b-bf78-f0a398298b01.png)

Note that `order.id` comes from the for-loop in the html. It is an input to the `updateOrder` function
we defined in `views.py` as the `pk` argument in `def updateOrder(request, pk):`

13. Lastly, we might want to delete an order. So Create a html called `delete.html` with the following:

```html
{% extends 'accounts/main.html' %}

{% load static %}

{% block content %}

<p> Are you sure you want to delete "{{item}}"?</p>

<form action="{% url 'deleteOrder' item.id %}" method="POST">
	{% csrf_token %}	

<a href="{% url 'home' %}">Cancel</a>
<input type="submit" name="Confirm">


</form>


{% endblock %}
```

14. At the end of `views.py` create a function called `deleteOrder` with the following:

```python
def deleteOrder(request, pk):
    order = Order.objects.get(id=pk)
    if request.method == "POST":
        order.delete()
        return redirect('/accounts/')
    context = {'item':order}
    return render(request, 'accounts/delete.html',context)
``` 

Note, that `order.delete()` is a Django command we could have done in the Django shell terminal too.

16. In `urls.py` add the following:

```python
path('delete_order/<str:pk>/', views.deleteOrder, name='deleteOrder'),
```

17. Then in `dashboard.html` update the `Delete` button with the following:

```html
<td><a class="btn btn-sm btn-danger" href="{% url 'deleteOrder' order.id %}">Delete</a></td>
```
Note that order.id comes from the `for` loop and is an input into `deleteOrder`.

You should see the following if you click on the `Delete` button for dishes:

![image](https://user-images.githubusercontent.com/29664888/158023214-5fb5d565-a36f-4ab9-bbab-81006025530f.png)

![image](https://user-images.githubusercontent.com/63326895/127310265-dca528c3-b39c-4735-925f-faa38f7d8cc5.png)

18. Copy the `Update` and `Delete` links from the `dashboard.html` and replace it with the same button names in `customer.html`:

```html
<td><a class="btn btn-sm btn-info" href="{% url 'updateOrder' order.id %}">Update</a></td>
<td><a class="btn btn-sm btn-danger" href="{% url 'deleteOrder' order.id %}">Delete</a></td>
```

![image](https://user-images.githubusercontent.com/29664888/158023265-529eb069-ec7e-4dad-af06-df6bdc8b75b5.png)

19. You may have noticed when you try to delete an order that you don't actually see the order name but `Order Object (1)` for example.
We actually want to see the name of the product. So in `views.py` add the following at the end of `class Order(models.Model):`

```python
    def __str__(self):
        return self.product.name
```

![image](https://user-images.githubusercontent.com/29664888/158023416-b153b8c4-1a02-4818-b173-4e472f7d293a.png)


## CSS and Styling

1. In `order_form.html` and `delete.html` add this:

```html
<br>

<div class="row">
	<div class="col-md-6">
		<div class="card card-body">



		</div>
	</div>
</div>

```

2. In `delete.html` give the buttons css:

```html
<a class="btn btn-warning" href="{% url 'home' %}">Cancel</a>
<input class="btn btn-danger" type="submit" name="Confirm">
```


***

Ref:  https://www.youtube.com/watch?v=EX6Tt-ZW0so&list=PL-51WBLyFTg2vW-_6XBoUpE7vpmoR3ztO&index=11

~~~~~~~~~~~~~~~~~~~Lesson 10:~~~~~~~~~~~~~~~~~~~~

!!! LOOK AT PHP FORMS HERE TOO !!!

Create Update & Delete with Model Forms
So by clicking create order, fill out a form, and then redirected
to pages and then update and delete orders

1. First go to the model.py

2. Go to the order class, note we want this one as it 
has linked to customer and product 

3. We are also going to create a form now. So create a new html
order_form.html which will handle the create and update and delete

4. Just like in product.html we will use extends...

{% extends 'accounts/main.html' %}

As well as static

{% load static %}

And block content

{% block content %}
{% endblock %}

5. Now add a form in the block

<form>
	
<input type="submit" name="Submit">

</form>

leave the styling for now

6. Then add a method type for the form, so whenever we submit
we want to submt as POST data:

<form method="POST">

7. Then the action is the url that the form submits to:

<form action="" method="POST">

...leave blank for now as it will depend on if its on update
or delete section...it will send back to the url 

8. Now lets go back to our views. And create a view called
create order:

def createOrder(request):

	context = {}

	return render(request, 'accounts/order_form.html', context)

9. Now lets create a template for this view. First lets add another url path in urls.py

path('create_order/', views.createOrder, name="createOrder")

so view, template, url all done

10. Now in dashboard lets add a link, so when you click the button "create order" you will be taken to a page (duplicating what we do in admin/)
So go to the link:

			<a class="btn btn-primary  btn-sm btn-block" href="">Create Order</a>

and update with:

<a class="btn btn-primary  btn-sm btn-block" href="{% url 'createOrder' %}">Create Order</a>

now run the server

`````````````````````````````Section 2````````````````````````````

11. Now lets create a file called forms.py or class based views can also be done:
But model forms are a lot easier to work with as you understand what your creating
and not django	handle everything.

So in your forms.py first:
from django.forms import ModelForm
from .models import Order

12. Now create the form as a class:
So call it the name of the model order then just add form to it:
class OrderForm(ModelForm):

	Then add under that:
	 class Meta:

	Now we need a minimum of two fields in that
	So first we want the model and the class we want is Order.
	ANd the fields we want all of them in the form so we say: '__all__'
	If not we could also say:
	fields = ['customer', 'product']

Final:

class OrderForm(ModelForm):
	class Meta:
		model = Order
		fields = '__all__'

	next we need to import this views.py before we render this out in our template

	from .forms import OrderForm

	then in the CreatOrder function:
	 we add:

	 form = OrderForm()
	  and add to context dict.

Final

def createOrder(request):
	form = OrderForm()
	context = {'form':form}

	return render(request, 'accounts/order_form.html', context)


13. Next go to the order_form.html:
We will setup a csrf token to send data securely

{% csrf_token %}

Then pass our form

{{form}}

Final:

{% block content %}

<form>

{% csrf_token %}

{{form}}
	
<input type="submit" name="Submit">

</form>

{% endblock %}

14. Now go back to createOrder and add

if request.method = 'POST':
	print('Printing POST:', request.POST)

Now add some data and submit, this data is now sent to the the
create_order url, (check the command line too), and then
send to this form as a POST method. THen we got back
a csrf token in the shell

Now say this to send it back to the form, and then form.save
is cool as it handles saving it to the database. 

if request.method == 'POST':
	# print('Printing POST:', request.POST)
	form = OrderFrom(request.POST)
	if form.is_valid():
		form.save()


Final:
	if request.method == 'POST':
		# print('Printing POST:', request.POST)
		form = OrderFrom(request.POST)
		if form.is_valid():
			form.save()
			return redirect('/')
			# so this redirect will send use back to our main dashboard

But one more change
is redirecting to the main template
...so by django shortcuts add redirect
from django.shortcuts import render, redirect

And make sure order is like this:

<form action="" method="POST">

{% csrf_token %}

{{form}}
	
<input type="submit" name="Submit">

</form>

# 11:37
So if we submit a new order, the order is processed and status is updated and the
last 5 orders is updated. And we were redirected back to the dashboard


15. 

Now we can create an update method to update that item for the update buttons,
only difference is that it should take us back to the create order form, it just 
needs to be prefilled. So lets create the update view:

def updateOrder(request):

	form = OrderForm()
	context = {'form':form}
	return render(request, 'accounts/order_form.html', context)

Final

def updateOrder(request, pk):
	form = OrderForm()
	context = {'form':form}
	return render(request, 'accounts/order_form.html', context)


Now in the url patterns add:

path('update_order/', views.updateOrder, name="updateOrder"),

We have to make it dynamic so:

path('update_order/<str:pk>/', views.updateOrder, name="updateOrder"),
path('update_order/<str:pk>/', views.updateOrder, name="updateOrder"),

and then also with def updateOrder(request): add def updateOrder(request, pk):

Now lets link that out by the href for the update button:

<td><a class = "btn btn-sm btn-info" href="">Update</a></td>

To

<td><a class = "btn btn-sm btn-info" href="{% url 'updateOrder' order.id %}">Update</a></td>

16.
Now to prefill the form
We Query the item from the view, get all the objects for that id =pk, then we
pass that to the OrderForm as in "instance"


def updateOrder(request, pk):

	order = Order.objects.get(id=pk)
	form = OrderForm(instance=order)
	context = {'form':form}
	return render(request, 'accounts/order_form.html', context)

Now in order to fill out the save process, which is the same process as in the createOrder:

def updateOrder(request, pk):

	order = Order.objects.get(id=pk)
	form = OrderForm(instance=order)

	if request.method == 'POST':
		form = OrderForm(request.POST, instance=order)
		if form.is_valid():
			form.save()
			return redirect('/')
	context = {'form':form}
	return render(request, 'accounts/order_form.html', context)


So if you update the data, your sending it to order_form.html, we didnt send it a url, so 
its sent to the url...update_order/ sends as a post method this view - updateOrder, takes the post data,
updates this instance, saves it and then redirects

17. Now lets delete an item, first create another form called delete.html then just copy the importing and block
tags from order_form.html , Then lets also ask the user if they want to delete it, then under two buttons, 1 to delete
the other to cancel. Note we need a csrf token as its a form with POST data.
Also the form actions is 'delete'

So first the form will send some post data to confirm the action, and a link for cancel and to confirm the action fo delete
with an input field. The input field needs a view or url...

{% extends 'accounts/main.html' %}
{% load static %}

{% block content %}

<p> Are you sure you want to delete "{{item}}"?</p>

<form action="{% url 'deleteOrder' item.id %}" method="POST">

{% csrf_token %}

<a href="{% url 'home' %}">Cancel</a>
<input type="submit" name="Confirm">

</form>

{% endblock %}

So now in views.py add the function, and we need the order line for the {{items}}
And also to confirm the request method:


def deleteOrder(request, pk):
	order = Order.objects.get(id=pk)
	if request.method == "POST":
		order.delete()
		return redirect('/')
	context = {'item':order}
	return render(request, 'accounts/delete.html')

Then also in urls:

path('delete_order/<str:pk>/', views.deleteOrder, name="deleteOrder"),

And then in the dashboard:

<td><a class = "btn btn-sm btn-danger" href="{% url 'deleteOrder' order.id %}">Delete</a></td>

And then one last update in models:

in the order class (table):
	def __str__(self):
		return self.product.name


18. Now let add some css styles and update the customer update and delete buttons

So from dashboard copy the update and delete html links as they refer to the same thing:

					<td><a class = "btn btn-sm btn-info" href="{% url 'updateOrder' order.id %}">Update</a></td>
					<td><a class = "btn btn-sm btn-danger" href="{% url 'deleteOrder' order.id %}">Delete</a></td>


19. Now for some styling go to delete.html:

add a br tag and a row:

<br>

<div class="row">
	<div class="col-md-6">
		<div class="card card-body">

		<p> Are you sure you want to delete "{{item}}"?</p>

		<form action="{% url 'deleteOrder' item.id %}" method="POST">

			{% csrf_token %}

			<a href="{% url 'home' %}">Cancel</a>

			<input type="submit" name="Confirm">

		</form>

		</div>
	</div>
</div>

Then add some styling for the button:


			<a class="btn btn-warning" href="{% url 'home' %}">Cancel</a>

			<input class="btn btn-danger" type="submit" name="Confirm">


20. Now style the order form, just create a row

<div class="row">
	<div class="col-md-6">
		<div class="card card-body">



		</div>
	</div>
</div>


***

Ref:  https://www.youtube.com/watch?v=EX6Tt-ZW0so&list=PL-51WBLyFTg2vW-_6XBoUpE7vpmoR3ztO&index=11
