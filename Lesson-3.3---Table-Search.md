Now a very important feature that you will always need on a website is searching functionality. And that is what we will cover here.

1. Firstly, do `pip install django-filter`

* note the dash when installing and the underscore when using * 

2. `settings.py`:

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'accounts',
    'django_filters',
]

```

3. Create file called `filters.py` with:

```python
import django_filters
from .models import *

class OrderFilter(django_filters.FilterSet):
	class Meta:
		model = Order 
		fields = '__all__'
```

4. Now in `views.py` add the filtering in the `customer` function:

```python
def customer(request, pk_test):
    customer = Customer.objects.get(id=pk_test)

    orders = customer.order_set.all()
    order_count = orders.count()

    myFilter = OrderFilter(request.GET, queryset=orders)
    orders = myFilter.qs

    context = {'customer':customer, 'orders':orders, 'order_count':order_count, 'myFilter':myFilter}

    return render(request, 'accounts/customer.html',context)

```
5. Now let us customize our `filter.py`:

```python
import django_filters
from django_filters import DateFilter, CharFilter

from .models import *

class OrderFilter(django_filters.FilterSet):

	start_date = DateFilter(field_name="date_created",lookup_expr='gte')
	end_date = DateFilter(field_name="date_created",lookup_expr='lte')
	note = CharFilter(field_name='note', lookup_expr='icontains')

	class Meta:
		model = Order 
		fields = '__all__'
		exclude = ['customer','date_created']
```

6. Add a `note` field to the `Order` class in `models.py`:

```python
note = models.CharField(max_length=200, null=True)
```

Do a makemigrations and migrate...

7. Update the `customer.html` page by removing category and replacing it with `note`:

```html
<div class="row">
	<div class="col-md">
		<div class="card card-body">
			<table class="table table-sm">
				<tr>
					<th>Product</th>
					<th>Note</th>
					<th>Date Orderd</th>
					<th>Status</th>
					<th>Update</th>
					<th>Remove</th>
				</tr>

				{% for order in orders %}
				<tr>

					<td>{{order.product}}</td> 
					<!-- or order.product.name -->
					<td>{{order.note}}</td> 
					<td>{{order.date_created}}</td> 
					<td>{{order.status}}</td>
					<td><a class="btn btn-sm btn-info" href="{% url 'updateOrder' order.id %}">Update</a></td>
					<td><a class="btn btn-sm btn-danger" href="{% url 'deleteOrder' order.id %}">Delete</a></td>

				</tr>
				{% endfor %}
			</table>
		</div>
	</div>
</div>
```

 ![image](https://user-images.githubusercontent.com/63326895/127402102-3c8e1df4-55fe-4985-88c0-d7c885e7a354.png)

***


Filter Form Table Search - Multi param search filter
using django filter package

1. first open your cmd and type:
pip install django-filter

2. Then go to the project and then in settings.py

add the following in INSTALLED_APPS

3. Note using this is very similar to model forms

4. Now add a file in accounts as filters.py

5. in filters.py add :

import django_filters

from .models import *

# which must inherit from django_filter.FilterSet)
class OrderFilter(django_filters.FilterSet):
	class Meta:
		model = Order
		fields = '__all__'

Then in our views we can import this
as
from .filters import OrderFilter

6. Now go to the view we want to render out
Which is in our customer page

so in the def customer... add:

myFilter = OrderFilter()

And update context
context = {'customer':customer,'orders':orders,'order_count':order_count,'myFilter':myFilter}

7. Now go to customer.html

And update search form like this:

<form method="get">
				{{myFilter.form}}

		    <button class="btn btn-primary" type="submit">Search</button>
		  </form>


8. Now lets do a query to render these orders, and then rebuild the data

myFilter = OrderFilter(request.GET, queryset=orders)
orders = myFilter.qs

9. So what happens now when we choose a filters is that
This data:
http://127.0.0.1:8000/customer/3/?customer=&product=3&date_created=&status=

Is sent to the view, the view is sent to the filter, filters down the queryset
and renders it out

10. Now lets add some further features, like a date range filter.
In filters.py do the following import

from django_filters import DateFilter

and also in the OrderFilter exclude with meta data (attributes):

exclude = ['customer','date_created']

11. Now lets create some custom attributes, and partial search

For the partial search you will need to update the model
for Order with:
	note = models.CharField(max_length=1000, null=True)

And then in customer.html replace Category with Note to 
see what we are acutally filtering


<div class="row">
	<div class="col-md">
		<div class="card card-body">
			<table class="table table-sm">
				<tr>
					<th>Product</th>
					<th>Note</th>
					<th>Date Orderd</th>
					<th>Status</th>
					<th>Update</th>
					<th>Remove</th>
				</tr>

				{% for order in orders %}
				<tr>
				<td>{{order.product}}</td>
				<td>{{order.note}}</td>
				<td>{{order.date_created}}</td>
				<td>{{order.status}}</td>
				<td><a class = "btn btn-sm btn-info" href="{% url 'updateOrder' order.id %}">Update</a></td>
				<td><a class = "btn btn-sm btn-danger" href="{% url 'deleteOrder' order.id %}">Delete</a></td>
				</tr>
				{% endfor %}

Adn then in admin add some text to the note field



Then in the filters.py add:
an extra import

...DateFilter, CharFilter


start_date = DateFilter(field_name="date_created",lookup_expr='gte')
end_date = DateFilter(field_name="date_created",lookup_expr='lte')
# icontains - ignores case senstivity
note = CharFilter(field_name='note',lookup_expr='icontains')

# 10/08/2020

Final:
class OrderFilter(django_filters.FilterSet):
	start_date = DateFilter(field_name="date_created",lookup_expr='gte')
	end_date = DateFilter(field_name="date_created",lookup_expr='lte')
	class Meta:
		model = Order
		fields = '__all__'
		exclude = ['customer','date_created']



***
Ref: https://www.youtube.com/watch?v=G-Rct7Na0UQ&list=PL-51WBLyFTg2vW-_6XBoUpE7vpmoR3ztO&index=13
