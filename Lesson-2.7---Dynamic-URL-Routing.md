
Dynamic URL Routing & Templates

Consider a website that has thousands of customers each with a unique customer page. You don’t necessarily need thousands of routes or urls to serve those pages, but you do need the ability to capture variables from the URL so that one route pattern can handle many different pages. In this lesson, we’ll explore a little bit more about Dynamic URL Patterns and values in Django.

We will be working with customer page.

1. `views.py`

```python
from django.shortcuts import render
from django.http import HttpResponse
# Create your views here.
from .models import *


def home(request):
	orders = Order.objects.all()
	customers = Customer.objects.all()

	total_customers = customers.count()

	total_orders = orders.count()
	delivered = orders.filter(status='Delivered').count()
	pending = orders.filter(status='Pending').count()

	context = {'orders':orders, 'customers':customers,
	'total_orders':total_orders,'delivered':delivered,
	'pending':pending }

	return render(request, 'accounts/dashboard.html', context)

def products(request):
	products = Product.objects.all()

	return render(request, 'accounts/products.html', {'products':products})

def customer(request, pk_test):
	customer = Customer.objects.get(id=pk_test)

	orders = customer.order_set.all()
	order_count = orders.count()

	context = {'customer':customer, 'orders':orders, 'order_count':order_count}
	return render(request, 'accounts/customer.html',context)
```

2. In `urls.py`

```python
from django.urls import path

from . import views

urlpatterns = [
    path('', views.home, name='home'),
    path('products/', views.products, name='products'),
    path('customer/<str:pk_test>/', views.customer, name='customer'),
]

```

3. customer.html:

```python
{%  extends 'accounts/main.html' %}

{% block content %}

	<br>

<div class="row">
	<div class="col-md">
		<div class="card card-body">
			<h5>Customer:</h5>
			<hr>
			<a class="btn btn-outline-info  btn-sm btn-block" href="">Update Customer</a>
			<a class="btn btn-outline-danger  btn-sm btn-block" href="">Delete Customer</a>

		</div>
	</div>

	<div class="col-md">
		<div class="card card-body">
			<h5>Contact Information</h5>
			<hr>
			<p>Email: {{customer.email}}</p>
			<p>Phone: {{customer.phone}}</p>
		</div>
	</div>

	<div class="col-md">
		<div class="card card-body">
			<h5>Total Orders</h5>
			<hr>
			<h1 style="text-align: center;padding: 10px">{{order_count}}</h1>
		</div>
	</div>
</div>


<br>
<div class="row">
	<div class="col">
		<div class="card card-body">
			<form method="get">

		    <button class="btn btn-primary" type="submit">Search</button>
		  </form>
		</div>
	</div>
	
</div>
<br>

<div class="row">
	<div class="col-md">
		<div class="card card-body">
			<table class="table table-sm">
				<tr>
					<th>Product</th>
					<th>Category</th>
					<th>Date Orderd</th>
					<th>Status</th>
					<th>Update</th>
					<th>Remove</th>
				</tr>

				{% for order in orders %}

				<tr>
					<td>{{order.product}}</td>
					<td>{{order.product.category}}</td>
					<td>{{order.date_created}}</td>
					<td>{{order.status}}</td>
					<td><a class="btn btn-sm btn-info" href="">Update</a></td>
					<td><a class="btn btn-sm btn-danger" href="">Remove</a></td>
				</tr>
				{% endfor %}

			</table>
		</div>
	</div>
</div>

{% endblock %}
```
4. dashboard.html

```python
{%  extends 'accounts/main.html' %}

{% block content %}

{%  include 'accounts/status.html' %}

<br>

<div class="row">
	<div class="col-md-5">
		<h5>CUSTOMERS:</h5>
		<hr>
		<div class="card card-body">
			<a class="btn btn-primary  btn-sm btn-block" href="">Create Customer</a>
			<table class="table table-sm">
				<tr>
					<th></th>
					<th>Customer</th>
					<th>Phone</th>
				</tr>

				{% for customer in customers %}
					<tr>
						<td><a class="btn btn-sm btn-info" href="{% url 'customer' customer.id %}">View</a></td>
						<td>{{customer.name}}</td>
						<td>{{customer.phone}}</td>
					</tr>
				{% endfor %}

			</table>
		</div>
	</div>

	<div class="col-md-7">
		<h5>LAST 5 ORDERS</h5>
		<hr>
		<div class="card card-body">
			<a class="btn btn-primary  btn-sm btn-block" href="">Create Order</a>
			<table class="table table-sm">
				<tr>
					<th>Product</th>
					<th>Date Orderd</th>
					<th>Status</th>
					<th>Update</th>
					<th>Remove</th>
				</tr>

				{% for order in orders %}
					<tr>
						<td>{{order.product}}</td>
						<td>{{order.date_created}}</td>
						<td>{{order.status}}</td>
						<td><a class="btn btn-sm btn-info" href="">Update</a></td>
						<td><a class="btn btn-sm btn-danger"href="">Delete</a></td>

					</tr>
				{% endfor %}

		
			</table>
		</div>
	</div>

</div>

{% endblock %}
```

5. `navbar.html`

```python
{% load static %}

<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
 <img src="{% static 'images/logo.png' %}">
  <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
    <span class="navbar-toggler-icon"></span>
  </button>
  <div class="collapse navbar-collapse" id="navbarNav">
    <ul class="navbar-nav">
      <li class="nav-item active">
        <a class="nav-link" href="{% url 'home' %}">Dashboard</a>
      </li>
      <li class="nav-item">
        <a class="nav-link" href="{% url 'products' %}">Products</a>
      </li>
    </ul>
  </div>
</nav>
```
Go to customer page, so one template is used to to render different pages
So pass in customer id into template then render that
specific customers details on the template

in the urls.py

we want to pass it in data like this:
    path('customer/3/',views.customer)


So then we also have to make the view dynamic, as we will pass
in the primary key  

1. Now in views go to the customer function:
add the pk as primary key as input

and then also add: 
```python
def customer(request, pk_test)
customer = Customer.objects.get(id=pk_test)
```
2. Then we use the angle brackets in the urls.py like so:

    path('customer/<str:pk_test>/',views.customer)

instead of str you can also use int (int:year) or slug fields

So you can try http://127.0.0.1:8000/customer/3/ for EXAMPLE
...no data is shown as its not been sent to the template

Like in customer.html:
```html
			<p>Email: {{customer.email}} </p>
			<p>Phone: {{customer.phone}}</p>
```
Also get the orders to display:
```html
orders = customer.order_set.all()

				{% for order in orders %}
				<tr>
				<td>{{order.product}}</td>
				<td>{{order.product.category}}</td>
				<td>{{order.date_created}}</td>
				<td>{{order.status}}</td>
				<td><a href="">Update</a></td>
				<td><a href="">Remove</a></td>
				</tr>
				{% endfor %}
```
!!! see how you can reference product.category from order!!!

For order count:
```python
	order_count = orders.count() and then put it in the h3 tag
```
3. Styling, for the buttons update and remove add some BS:
```html
<a class = "btn btn-sm btn-info">
<a class = "btn btn-sm btn-danger">

<td><a class = "btn btn-sm btn-info" href="">Update</a></td>
<td><a class = "btn btn-sm btn-danger" href="">Remove</a></td>
```
Lesson 9.5:

https://www.youtube.com/watch?v=HsyPaQ_B8kY&list=PL-51WBLyFTg2vW-_6XBoUpE7vpmoR3ztO&index=10
How we know build on the links:

in url patterns...give them names

```python
urlpatterns = [
    path('', views.home),
    path('products/', views.products),
    path('customer/<str:pk_test>/',views.customer),
]
```

to

```python
urlpatterns = [
    path('', views.home, name="home"),
    path('products/', views.products,name="products"),
    path('customer/<str:pk_test>/',views.customer,name="customer"),
]
```


1. Now finish up our dashboard and update buttons on the dashboard:
Go here:
```html
				{% for customer in customers %}
				<tr>
					<td>{{customer.name}}</td>
					<td>{{customer.phone}}</td>

				</tr>
```

    and add a button below <tr> first a link and then a dyamic url:

```html
<td><a href=" {% url 'customer' customer.id %}">View</td>
```

2. Similarly, Now finish up the links for the navbar:
```html
        <a class="nav-link" href="{% url 'home' %}">Dashbaord</a>
      </li>
      <li class="nav-item">
        <a class="nav-link" href="{% url 'products' %}">Products</a>
```

Side add a blank heading to line up table in dashboard:
```html
<th></th>

<div class="row">
	<div class="col-md-5">
		<h5>CUSTOMERS:</h5>
		<hr>
		<div class="card card-body">
			<a class="btn btn-primary  btn-sm btn-block" href="">Create Customer</a>
			<table class="table table-sm">
				<tr>
					<th></th>
					<th>Customer</th>
					<th>Phone</th>
				</tr>
```
3. Add some BS to the dashboard buttons for view, update, and delete

```
class = "btn btn-sm btn-info"
class = "btn btn-sm btn-danger"
```

Notice if you hover over the view you see the customer id using the dynamic url.
![image](https://user-images.githubusercontent.com/63326895/127292733-861d9a5f-b281-481c-970d-adffda4a973a.png)


***

Ref: https://www.youtube.com/watch?v=HhjnQIpXqPc&list=PL-51WBLyFTg2vW-_6XBoUpE7vpmoR3ztO&index=9