# Lesson QuerySet to HTML

Ok so now we want to start putting some data into our pages. So we will have to connect our data from our database to the html somehow. To do this
we need to remember the Django MTV (Model-Template-View) structure. That is the model is to define and manage data to and from the database. Then in the
view we can access and store the variables we defined in the model like we did in the shell in the previous lesson. The view will do the queryset and then output an html and django will present it to the user. So the terminology that Django uses for serving/showing html pages is called templates. In the actual html pages or templates we can access the variables stored in views, these variables are also known as template tags. We can do similar queries in htmls/templates as we did in the shell too.

Let us begin!

We can view the information of the customers, products, and orders in the admin page but the users cannot see it as they are restricted from the admin page. We only want to display certain information on our dashboard to users. So it should look something like this:

![image](https://user-images.githubusercontent.com/63326895/122194083-64b58a00-ce95-11eb-840e-21b74316d067.png)

Ok, so how are we going to get all this information? Well, let us first look at the `status.html` section. It has variables that store information regarding the `total orders`, `orders delivered`, and `orders pending`. So these variables must have been queried in `view.py` somewhere, remember we got these values in the previous lesson? Now we just need to add it to correct function in the `views.py` file. Since the `url` we want to display the data is in `dashboard.html` we know we need to add the variables in `home()` function as shown below. Firstly, we need to import the `model` classes so we can use it in `views.py` with `from .models import *`. Now to pass the data to the html, it needs to be in the format of dictionary. So you will see below we created a dictionary called `context` and passed all the variables to the render function as shown below:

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
1. Update dashboard.html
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

2. Update view.py


3. Update products.html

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

We want to fill out the product page by querying from the DB and display in the HTMl, we do this in views.
So in accounts/views.py first add
```
    from .models import *
```
Then in the products funtion add, so we can now pass them into the template:
```
    products = Product.objects.all()
```
And then also add it to the render:
```
    return render(request, 'accounts/products.html', {'products':products})
```
Note we call {'name_of_key':key}
So now we can use products in the templates

Now you can go to the template for products.html and add the loop just under the table column names

So make a for loop:

```

						{% for i in products %}
						<tr>
							<td>{{i.name}}</td>
						</tr>
						{% endfor %}

```
Note:
```
The <table> tag defines an HTML table. Each table row is defined with a <tr> tag. Each table header is
 defined with a <th> tag. Each table data/cell is defined with a <td> tag. By default, the text in <th> elements are bold and centered.
```

```html
						{% for i in products %}

							{{i.name}}

						{% endfor %}
```
Would just print the names, one next to each other not in a row
```html
						{% for i in products %}
						<tr>
							{{i.name}}
						</tr>		
						{% endfor %}
```
Does the same as the previous step as you must assign the variable with the <td> tag to indicate
it needs to be assigned to a cell
```html

						{% for i in products %}
						
							<td>{{i.name}}</td>
							
						{% endfor %}
```
Now this one assigns it to a cell but in one row we we want for each new row assign a new variable.

Note difference between:
```html

						<tr> # Specifies only in one row assign these data values in the table
							<td>Product</td>
							<td>Category</td>
							<td>Price</td>
						</tr>
```
And: # only in one row assign these as headers
```html
						<tr>
							<th>Product</th>
							<th>Category</th>
							<th>Price</th>
						</tr>

```
2. Now to fill out the rest of the products info like category and price, just add it to the for loop:
```html
						{% for i in products %}
						<tr>
							<td>{{i.name}}</td>
							<td>{{i.category}}</td>
							<td>{{i.price}}</td>
						</tr>
						{% endfor %}

```
3. Now lets fill out the rest of the pages, start with the dashboard...
Go to views.py then the dashboard function "home" and query out all the variables we want to display in the template:

```python
orders = Order.objects.all()
customers = Customer.objects.all()

context = {'orders':orders, 'customers':customers}
```
and then add context to the return render:
```
    return render(request, 'accounts/dashboard.html',context)
```

4. Now go to dashboard template, and under the </tr> tag
for the "CUSTOMERS Card" add:
```python
	{% for customer in customers %}
	<tr>
		<td>{{customer.name}}</td>
		<td>{{customer.phone}}</td>

	</tr>

	{% endfor %}
```
Also changes
```python
				<tr>
					<th></th>
					<th>Customer</th>
					<th>Phone</th>
				</tr>

				from

				<tr>
					<th></th>
					<th>Customer</th>
					<th>Orders</th>
				</tr>
```

5. Now do the same a little below for the "last 5 orders"
```python
				{% for order in orders %}
				<tr>
					<td>{{order.product}}</td>
					<td>{{order.date_created}}</td>
					<td>{{order.status}}</td>
				</tr>

				{% endfor %}
```
Side: changed date_created from date_creatd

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
