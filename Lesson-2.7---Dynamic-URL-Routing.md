
# Dynamic URL Routing & Templates

Consider a website that has thousands of customers each with a unique customer page. You don’t necessarily need thousands of routes or urls to serve those pages, but you do need the ability to capture variables from the URL so that one route pattern can handle many different pages. In this lesson, we’ll explore a little bit more about Dynamic URL Patterns and values in Django.

We will be working with customer page. In the `views.py` function relating to the `customer.html` page we will add a new input to the function `def customer()`, that is we will `pk_test` argument, pk usually stands for primary key. What we want to do is to get only the information of a specific customer. Just like how we did it with the shell using he `id` field. We also want the order information specific to the customer as well and then we want to send this information as a dictionary to the template html. See the code below on how we will do this:

```python
def customer(request, pk_test):
	customer = Customer.objects.get(id=pk_test)

	orders = customer.order_set.all()
	order_count = orders.count()

	context = {'customer':customer, 'orders':orders, 'order_count':order_count}
	return render(request, 'accounts/customer.html',context)
```

![image](https://user-images.githubusercontent.com/29664888/157827181-77da3802-68b0-4db6-9263-f8a1cecbacf1.png)

Remember we used this in the shell lesson, the `orders = customer.order_set.all()` allows us to inherit from the parent `customer` class due to:

![image](https://user-images.githubusercontent.com/29664888/157826962-195c395c-03b1-4a96-89ae-1f3a6d7650bc.png)

Now the `pk_test` argument needs to come from somewhere right? Yes, it will come from the url as a dynamic variable. So we need to update the `urls.py` links. We will update `customer` url with `customer/<str:pk_test>`. That means the url must receive a string variable in the url which will be used to identify the unique customer. Note, you can also accept integers or dates, like `<int:year>`.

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

![image](https://user-images.githubusercontent.com/29664888/157827668-770e6edc-c8bc-4e8c-b91b-5eb9b99db1a5.png)

We could also make it static like this `path('customer/1/',views.customer)` but then that url will always only refer to the customer
with that id.

Ok, lastly we need to update the `customer.html` page with the unique customer information. This is quite similar to how we did it with the previous pages
using the template tags:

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

![image](https://user-images.githubusercontent.com/29664888/157828125-193f9cb0-b306-42cc-814f-0f13a5ee1eea.png)

Lastly, how do we bring all of this together! Well now we need to update the `dashboard.html`. Here we need to select the specific
customer we want. So what we are going to do is add this line `<td><a class="btn btn-sm btn-info" href="{% url 'customer' customer.id %}">View</a></td>`
next to the customer details like this:

![image](https://user-images.githubusercontent.com/29664888/157828541-9a5a27ed-fa7c-4e0e-b9ec-5769f75acf9b.png)

So the full code for `dashboard.html` would be:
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

Now if you refresh your browser you should see:

![image](https://user-images.githubusercontent.com/29664888/157829016-b93a8c6a-b04b-40d4-9e8b-fe450a3a0b83.png)

If you click on any of the the `View` button for `Jack Frost` you will get this for example:

![image](https://user-images.githubusercontent.com/29664888/157829113-b08a1864-4afd-4188-8ecb-02c9e52ead67.png)

You will also see in the url now a number associated to the customer which is their unique `id`:

![image](https://user-images.githubusercontent.com/29664888/157831337-d5143774-1e30-426a-a784-607ede74c483.png)


Pretty cool right! Now where does this come from. Well its from this template tag `{% url 'customer' customer.id %}`. How does it work?
First note, any time we want to perform some kind of operation (like `for-loops` or `url` operations) we use single curly brackets with percent signs like `{% do_something %}`, if you want to refer to a variable its double curly brackets `{{}}`. So how does it work? So `{% url %}` is a Django default template tag, the next argument it looks for is the name of the url in `urls.py` and in this case its `customer` as defined in:

![image](https://user-images.githubusercontent.com/29664888/157830677-b3510e7a-5211-42c4-abc4-10638330b35a.png)

And then it checks in the class `views.customer` for a dictionary that was passed to the html namely `customer` and then retrieves the field `id` for that customer. This might be confusing, but over time you will get use to it.

# Update Navbar

Ok, one last thing. Let us modify the navbar with the url template tag.

Let us first add a logo image, you can use this one and store in `/static/images/` folder:

![logo](https://user-images.githubusercontent.com/29664888/157833979-ec6d1c78-5ba1-482c-b3a2-05d0b4d85cd6.png)

Now to add images using Django template tags you can `{% load static %}` at the top of the page and then 
add `<img src="{% static 'images/logo.png' %}">` to your code. Then we are going to add links to the
`Dashboard` button using: `{% url 'home' %}` and `Products` `{% url 'products' %}`. See the full code below:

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

![image](https://user-images.githubusercontent.com/29664888/157832633-6f332c0e-5188-4fbb-bb1a-9e0802334de4.png)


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