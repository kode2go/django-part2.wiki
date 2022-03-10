# Page Setup

The previous lesson was aimed at getting you properly setup. You should follow these instructions for any site you start.

Now we will start the first of many projects which is a basic customer relations website.

1. Following on from the previous lesson, update `accounts/views.py` so it only has the following:

```python
from django.shortcuts import render

def home(request):
    return render(request, 'accounts/dashboard.html')

def products(request):
    return render(request, 'accounts/products.html')

def customer(request):
    return render(request, 'accounts/customer.html')

```

![image](https://user-images.githubusercontent.com/29664888/157607630-6019437b-9cda-42f1-8334-70abea51d0c3.png)


2. Update `accounts/urls.py` so it only looks like this:

```python
from django.urls import path

from . import views

urlpatterns = [
    path('', views.home, name='home'),
    path('products/', views.products, name='products'),
    path('customer/', views.customer, name='customer'),
]
```

3. Now we need to create quite a few html files inside the folder `accounts/templates/accounts`: 

We need

1. `main.html`
2. `dashboard.html`
3. `products.html`
4. `customer.html`
5. `navbar.html`

![image](https://user-images.githubusercontent.com/29664888/157608270-3fbf24d5-e6ba-4337-9dbd-73900295eaf7.png)

Now in each of the files add the following:

3.1 For `main.html`, it must have the following:

```html

<!DOCTYPE html>
<html>
<head>
	<title>CRM</title>

    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap.min.css" integrity="sha384-ggOyR0iXCbMQv3Xipma34MD+dH/1fQ784/j6cY/iJTQUOhcWr7x9JvoRxT2MZw1T" crossorigin="anonymous">

</head>
<body>

{% include 'accounts/navbar.html' %}

{% block content %}
 # The child template will sit in here, be it products, customer...

{% endblock %}

<hr>
<h5>Our Footer</h5>

</body>

<script src="https://code.jquery.com/jquery-3.3.1.slim.min.js" integrity="sha384-q8i/X+965DzO0rT7abK41JStQIAqVgRVzpbzo5smXKp4YfRvH+8abtTE1Pi6jizo" crossorigin="anonymous"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.14.7/umd/popper.min.js" integrity="sha384-UO2eT0CpHqdSJQ6hJty5KVphtPhzWj9WO1clHTMGa3JDZwrnQq4sF86dIHNDz0W1" crossorigin="anonymous"></script>
<script src="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/js/bootstrap.min.js" integrity="sha384-JjSmVgyd0p3pXB1rRibZUAYoIIy6OrQ6VrjIEaFf/nJGzIxFDsf4x0xIM+B07jRM" crossorigin="anonymous"></script>

</html>

```

![image](https://user-images.githubusercontent.com/29664888/157608650-db1954d9-6ec6-47cf-a503-fc406149460d.png)


3.2 `dashboard.html` must have the following:

```html
{% extends 'accounts/main.html' %}

{% block content %}
	
<p>dashboard</p>

{% endblock %}
```

3.3 `products.html` must have the following:

```html
{% extends 'accounts/main.html' %}

{% block content %}
	
<p>products</p>

{% endblock %}
```

3.4 `customer.html` must have the following:

```html
{% extends 'accounts/main.html' %}

{% block content %}
	
<p>customer</p>

{% endblock %}
```

3.5  `navbar.html` that has:

```html
<h1> Navbar </h1>
<hr>

```

And that is it. Refresh your browser at `localhost:8000` and you should see the following:

![image](https://user-images.githubusercontent.com/29664888/157608926-7b4ca10c-92bf-4d92-9a5c-06e34c0ce475.png)


This is an error 404 page which happens in debug mode. We have not specified a page for this url.

If we go to `http://localhost:8000/accounts/` you should see:

![image](https://user-images.githubusercontent.com/29664888/157609082-808b32b7-2726-4541-bc18-35054d56c740.png)

And `http://localhost:8000/accounts/products/` and `http://localhost:8000/accounts/customer/` you should see similar pages.

> What was all the stuff we added in the html pages?
>> Well, let us start with the `main.html` page:

- at line 6, we just added bootstrap CDN path which can be found here: https://getbootstrap.com/docs/4.3/getting-started/introduction/ 

- at line 11, we are using a useful body tag: `{% include 'accounts/navbar.html' %}` which adds a `navbar.html` code to all pages 

- at line 13 to 16 we have `{% block content %}` body tags that specifies certain html pages when their url is called. This allows us to separate
and scale pages more efficiently. You will notice in the other html files, they all have `{% block content %}` and html code inside it. This code
will be placed in the the `{% block content %}` in the `main.html` page.

- at line 23 to 25, we are adding some JavaScript - makes the pages more dynamic

>> Lastly, you will see in the other html pages, except `navbar.html` the line `{% extends 'accounts/main.html' %}` that just means `main.html` is
the base html that is used.

## Making The Site Look Nice - Adding CSS

4. Now lets add some CSS, firstly let us do the `navbar.html` file first.
Go to: https://getbootstrap.com/docs/4.0/components/navbar/ choose the `Nav` html code and copy it
and paste it into `navbar.html`:

Then make some changes, remove:
- disabled
-  <span class="sr-only">(current)</span>

To change colour scheme from light to dark:

```html
<nav class="navbar navbar-expand-lg navbar-light bg-light">

```
To
```html
<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
```

Your code should look like this that you must add to `navbar.html`:

```html

<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
  <a class="navbar-brand" href="#">Navbar</a>
  <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
    <span class="navbar-toggler-icon"></span>
  </button>
  <div class="collapse navbar-collapse" id="navbarNav">
    <ul class="navbar-nav">
      <li class="nav-item active">
        <a class="nav-link" href="#">Dashboard</a>
      </li>
      <li class="nav-item">
        <a class="nav-link" href="#">Products</a>
      </li>
    </ul>
  </div>
</nav>

```

![image](https://user-images.githubusercontent.com/29664888/157611515-2ea37bfe-86b9-4a33-9f04-e7cd6ba8767a.png)


5. Now create a `status.html` file, with the following code: 
https://github.com/divanov11/crash-course-CRM/blob/Part-3-Templates-and-Inheritance/crm1_v3_templates/accounts/templates/accounts/status.html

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
			    	<h3 class="card-title"></h3>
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
			    	<h3 class="card-title"></h3>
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
			    	<h3 class="card-title"></h3>
			  	</div>
			</div>
		</div>
	</div>
</div>

```

![image](https://user-images.githubusercontent.com/29664888/157611620-10986006-619a-4209-a181-20d823d3331d.png)


6. Now we are going to build the `dashboard.html` layout, get the the html code, and copy everything and put it inside the `block content tags`, here is the link:
https://github.com/divanov11/crash-course-CRM/blob/Part-3-Templates-and-Inheritance/crm1_v3_templates/accounts/templates/accounts/dashboard.html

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
					<th></th>
					<th>Customer</th>
					<th>Orders</th>
				</tr>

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
		
			</table>
		</div>
	</div>

</div>

{% endblock %}
```

![image](https://user-images.githubusercontent.com/29664888/157611165-e8f5e8f4-ebf6-4597-95c6-639d8eeca41a.png)


7. Now add some css to the status columns, get the css from 
https://github.com/divanov11/crash-course-CRM/blob/Part-3-Templates-and-Inheritance/crm1_v3_templates/accounts/templates/accounts/main.html
Then go to `main.html` and add the code under the last `<link rel...>`

```
<style>		
		#logo{
		}

		body{
			background-color: #ebeff5;
		}
		
		#total-orders{
			background-color: #4cb4c7;
		}
		
		#orders-delivered{
			background-color: #7abecc;
		}
		
		#orders-pending{
			background-color: #7CD1C0;
		}

	</style>

```

![image](https://user-images.githubusercontent.com/29664888/157611095-a2c177d6-3ee0-49f1-bf73-b96bce9c434b.png)


8. For the `products.html` page, we just adding a table:
From the link:
https://github.com/divanov11/crash-course-CRM/blob/Part-3-Templates-and-Inheritance/crm1_v3_templates/accounts/templates/accounts/products.html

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
						
					</table>
				</div>
			</div>
			
		</div>

{% endblock content %}
```

![image](https://user-images.githubusercontent.com/29664888/157611237-b42123e8-8d61-47da-84ce-766df09d0fed.png)


9. Now for the `customers.html` page, from the link:
https://github.com/divanov11/crash-course-CRM/blob/Part-3-Templates-and-Inheritance/crm1_v3_templates/accounts/templates/accounts/customer.html

We have 3 rows, tables, search bar, and another table

```html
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
			<p>Email: </p>
			<p>Phone: </p>
		</div>
	</div>

	<div class="col-md">
		<div class="card card-body">
			<h5>Total Orders</h5>
			<hr>
			<h1 style="text-align: center;padding: 10px"></h1>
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

			</table>
		</div>
	</div>
</div>

{% endblock %}

```

![image](https://user-images.githubusercontent.com/29664888/157611304-77991853-9881-4476-9948-cd0bf0e1ba9c.png)


Main Page:

![image](https://user-images.githubusercontent.com/29664888/157610999-548061e5-f2f9-4a44-9830-bc5e8ee85c09.png)


Products:
![image](https://user-images.githubusercontent.com/29664888/157610890-e610e86f-5240-4cad-8894-a10664104166.png)


Customer:

![image](https://user-images.githubusercontent.com/29664888/157610827-cb552de8-954d-4220-8c05-eaac2fb86cee.png)



That is all fine. Well done - a lot was covered!
