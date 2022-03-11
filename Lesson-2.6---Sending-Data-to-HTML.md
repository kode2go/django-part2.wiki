# Lesson QuerySet to HTML

Ok so now we want to start putting some data into our pages. So we will have to connect our data from our database to the html somehow. To do this
we need to remember the Django MTV (Model-Template-View) structure. That is the model is to define and manage data to and from the database. Then in the
view we can access and store the variables we defined in the model like we did in the shell in the previous lesson. The view will do the queryset and then output an html and django will present it to the user. So the terminology that Django uses for serving/showing html pages is called templates. In the actual html pages or templates we can access the variables stored in views, these variables are also known as template tags. We can do similar queries in htmls/templates as we did in the shell too.

Let us begin!

We can view the information of the customers, products, and orders in the admin page but the users cannot see it as they are restricted from the admin page. We only want to display certain information on our dashboard to users. So it should look something like this:

![image](https://user-images.githubusercontent.com/63326895/122194083-64b58a00-ce95-11eb-840e-21b74316d067.png)

Ok, so how are we going to get all this information? Well, let us first look at the `status.html` section. It has variables that store information regarding the `total orders`, `orders delivered`, and `orders pending`. So these variables must have been queried in `view.py` somewhere, remember we got these values in the previous lesson? Now we just need to add it to correct function in the `views.py` file. Since the `url` we want to display the data is in `dashboard.html` and `status.html` is an extension of `dashboard.html` we know we need to add the variables in `home()` function as shown below. Firstly, we need to import the `model` classes so we can use it in `views.py` with `from .models import *`. Now to pass the data to the html, it needs to be in the format of dictionary. So you will see below we created a dictionary called `context` and passed all the variables to the render function as shown below:

```python
from django.shortcuts import render
from .models import *


def home(request):
	orders = Order.objects.all()
	customers = Customer.objects.all()

	total_orders = orders.count()
	delivered = orders.filter(status='Delivered').count()
	pending = orders.filter(status='Pending').count()

	context = {'orders':orders, 'customers':customers,
	'total_orders':total_orders,'delivered':delivered,
	'pending':pending }

	return render(request, 'accounts/dashboard.html', context)
```

![image](https://user-images.githubusercontent.com/29664888/157810282-5ff9e4ec-6f42-4e28-a9dc-86ff64f66f5d.png)


For the other pages we need `products` data, here we just passed as a dictionary inside the function:

```
def products(request):
	products = Product.objects.all()

	return render(request, 'accounts/products.html', {'products':products})

def customer(request):
	return render(request, 'accounts/customer.html')

```

![image](https://user-images.githubusercontent.com/29664888/157810301-0d066103-6548-400a-b96d-cba6ff07f546.png)

Ok, so how do we know access these variables in html page itself. Let us first do the `status.html` page. So we have the fields
`Total Orders`, `Orders Delivered`, and `Orders Pending`. We also have variables with similar names. So if we want to use it
in the html page we just use double curly brackets with the variable name like `{{var_name}}`. In our case we will be using
`{{total_orders}}` for example. We place these in the empty place holders by the h3 tags: `<h3 class="card-title"></h3>` which becomes:
`<h3 class="card-title">{{total_orders}}</h3>`. Now for all of them we do the following:
 
```html
<br>

<div class="row">
	<div class="col">
		<div class="col-md">
			<div class="card text-center text-white  mb-3" id="total-orders">
			  	<div class="card-header">
			  		<h5 class="card-title">Total Orders</h5>
			  	</div>
			  	<div class="card-body">
			    	<h3 class="card-title">{{total_orders}}</h3>
			  	</div>
			</div>
		</div>
	</div>

	<div class="col">
		<div class="col-md">
			<div class="card text-center text-white  mb-3" id="orders-delivered">
			  	<div class="card-header">
			  		<h5 class="card-title">Orders Delivered</h5>
			  	</div>
			  	<div class="card-body">
			    	<h3 class="card-title">{{delivered}}</h3>
			  	</div>
			</div>
		</div>
	</div>

	<div class="col">
		<div class="col-md">
			<div class="card text-center text-white  mb-3" id="orders-pending">
			  	<div class="card-header">
			  		<h5 class="card-title">Orders Pending</h5>
			  	</div>
			  	<div class="card-body">
			    	<h3 class="card-title">{{pending}}</h3>
			  	</div>
			</div>
		</div>
	</div>
</div>
```

Now run your server and go to the `dashboard.html` page. Note that you may see an indent error like this:

![image](https://user-images.githubusercontent.com/29664888/157811179-53e14325-485c-4ccc-91c8-c23a9d562325.png)

Again, just fix it by selecting everything in the file and clicking on `Fix indention`:

![image](https://user-images.githubusercontent.com/29664888/157811267-4c5d28d6-1a88-4a9b-810f-b8dc786cc439.png)

This happens sometimes if you copy and past code.

So if you run your server and go to the browser you should see the following:

![image](https://user-images.githubusercontent.com/29664888/157811405-ebb32cea-e884-4f5c-b7c4-abd3b819dddd.png)

Now we still need to fill in the customer and order information. We do that in the same way. For example the customer name and phone number
we can access with `{{customer.name}}` and `{{customer.phone}}` and the order information with `<td>{{order.product}}</td>`,`<td>{{order.date_created}}</td>`,`<td>{{order.status}}</td>`. 

But that will only show single customer or order information, we want to see all of them. So we can use a simple `for-loop` using `{% for i in list %}` like this:

```html
{% for customer in customers %}
<tr>
	<td>{{customer.name}}</td>
	<td>{{customer.phone}}</td>
</tr>
{% endfor %}
```

You must end the `for-loop` with `{% endfor %}`

> Note, we are not covering HTML in this course so if you are not sure what <h3> and <td> refer to then just copy and paste we are doing for now.

Now update `dashboard.html` with the following:
```html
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
					<th>Customer</th>
					<th>Phone</th>
				</tr>

				{% for customer in customers %}
					<tr>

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
						<td><a href="">Update</a></td>
						<td><a href="">Delete</a></td>

					</tr>
				{% endfor %}

		
			</table>
		</div>
	</div>

</div>

{% endblock %}

```
![image](https://user-images.githubusercontent.com/29664888/157813108-601cbb38-3b1f-4f93-a471-168d52ed72f9.png)
![image](https://user-images.githubusercontent.com/29664888/157813147-7da1ef52-a352-48bd-ab00-c5d9ea9fffa7.png)


Refresh your browser and you should see:

![image](https://user-images.githubusercontent.com/29664888/157812857-da38b27d-7ca5-436c-b16a-357b2941c848.png)


Now let us update the `products.html` page as well:

```html
{%  extends 'accounts/main.html' %}

{% block content %}

		<br>

		<div class="row">
			<div class="col-md">
				<div class="card card-body">
					<h5>Products</h5>
				</div>
				<div class="card card-body">
					<table class="table">
						<tr>
							<th>Product</th>
							<th>Category</th>
							<th>Price</th>
						</tr>

						{% for i in products %}
							<tr>
								<td>{{i.name}}</td>
								<td>{{i.category}}</td>
								<td>{{i.price}}</td>
							</tr>
						{% endfor %}
						
					</table>
				</div>
			</div>
			
		</div>

{% endblock content %}
```
![image](https://user-images.githubusercontent.com/29664888/157813183-93214c67-8bf0-49b7-8680-52efa295f25e.png)

Now if you refresh your page you should see:

![image](https://user-images.githubusercontent.com/29664888/157813247-b385893a-d8d1-43d5-9f4d-e8d613bd0c67.png)




6. Now create some buttons for update and remove
```python
<td><a href="">Update</a></td>
<td><a href="">Delete</a></td>
```
7. Now add some stats with the dashboard, 

Note, don't try and query in tempalte html,
do the query in the view, then just pass that
variable to template. So in view.py in home function add:
```python
total_customers = customers.count()
# total_orders = Order.objects.all().count()
total_orders = orders.count()
delivered = orders.filter(status='Delivered').count()
pending = orders.filter(status='Pending').count()
```
Then add to context:
```python
context = {'orders':orders, 'customers':customers,
	'total_customers':total_customers,'total_orders':total_orders,
	'delivered':delivered,'pending':pending}
```
Note the reason why we can use theses in status
as it is inheriting or is a child of dashboard.

Sow add the variables in the card titles:
```
<h3 class="card-title"> HERE </h3>

<h3 class="card-title">{{total_orders}}</h3>
<h3 class="card-title">{{delivered}}</h3>
<h3 class="card-title">{{pending}}</h3>
```
