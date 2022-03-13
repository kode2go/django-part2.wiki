So we saw how we can easily add form in Django. There is parent-child relationship between customer and product. So we want the parent or customer to add a product not an external form to select the product and the customer. So we are going to improve the flow of our forms here too. Note there are more sophisticated ways of choosing products that you find on most e-commerce pages but that will take time to learn. This course is still teaching the fundamentals!

1. In `customer.html` update the delete button to place order and add `{{customer.name}}` in `<h5> Customer` tag :

```html
{%  extends 'accounts/main.html' %}

{% block content %}

	<br>

<div class="row">
	<div class="col-md">
		<div class="card card-body">
			<h5>Customer: {{customer.name}}</h5>
			<hr>			
			<a class="btn btn-outline-info  btn-sm btn-block" href="">Update Customer</a>
			<!-- Change Delete to Place -->
			<a class="btn btn-outline-info  btn-sm btn-block" href="{% url 'createOrder' customer.id%}">Place Order</a>

		</div>
	</div>

```

![image](https://user-images.githubusercontent.com/29664888/158024506-c0e374ab-ee31-4bbd-8ff8-5e0b5b5149bd.png)


2. In `dashboard.html` remove `Create Order`:

```html
	<div class="col-md-7">
		<h5>LAST 5 ORDERS</h5>
		<hr>
		<div class="card card-body">
			<!-- Remove Button - Create Order -->
<!-- 			<a class="btn btn-primary  btn-sm btn-block" href=">Create Order</a> -->
			<table class="table table-sm">
				<tr>
					<th>Product</th>
					<th>Date Orderd</th>
					<th>Status</th>
					<th>Update</th>
					<th>Remove</th>
				</tr>

```

3. In `views.py` add the `customer` field and `pk`.
Also we want to prefill the form so we need to pass an instance of the customer to the form.
Note in updateOrder we used Orderform(instance... and createOrder we use Orderform(initial...)

```python
# pass in primary key of customer
def createOrder(request,pk):
    #add
    customer = Customer.objects.get(id=pk)
    # note that we do not send this now to order_form.html, 
    #...since customer is already being sent to customer.html we can use it anywhere
    #...as I was thinking we should put customer in the context...but no we don't need to
    
    if request.method == 'POST':
        print('Printing POST:', request.POST)
        form = OrderForm(request.POST)
        if form.is_valid():
            form.save()
            return redirect('/accounts/')
            # will send us back to dashboard

    form = OrderForm(initial={'customer':customer})

    context = {'form':form}
    return render(request,'accounts/order_form.html',context)
```
4. In `urls.py` update `create_order` to be dynamic:

```python
from django.urls import path

from . import views

urlpatterns = [
    path('', views.home, name='home'),
    path('products/', views.products, name='products'),
    # path('create_order/', views.createOrder, name='createOrder'),
    # update create_order with url of order
    path('create_order/<str:pk>', views.createOrder, name='createOrder'),
    path('update_order/<str:pk>/', views.updateOrder, name='updateOrder'),
    path('delete_order/<str:pk>/', views.deleteOrder, name='deleteOrder'),
    path('customer/<str:pk_test>/', views.customer, name='customer'),
    
]
```

Now to test it all works, let us click on `View` for `Jack Frost`,

![image](https://user-images.githubusercontent.com/29664888/158024910-25534fe3-cb73-4ad8-85fc-6314ebeae4d0.png)

And then you should then see:

![image](https://user-images.githubusercontent.com/29664888/158024787-0023d7f1-1e4c-4ae8-b68b-0e38b2ddb880.png)

Then you click on place order and you should see:

![image](https://user-images.githubusercontent.com/29664888/158024738-2b7d4ad6-a92a-4597-a6c9-1e62f6e968a4.png)

Notice, the customer name is already filled in.

***
