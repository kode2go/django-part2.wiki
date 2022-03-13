This is start of section 3 and tackled some more of advanced concepts.

So we know we can add items and create orders in the admin page but we want that same functionality on the site itself. This where we are going to create forms to do the same thing!

## Form Functionality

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

Note, the `{% csrf_token% }` is used to send data securely. If you don't have that you will get an error.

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

6. Now we are going to create a form. There are many ways to do this in Django. We can use class based views but modelforms are a lot easier to work with as you understand what your creating. So create a file called `forms.py` and add the following:

```python
from django.forms import ModelForm
from .models import Order

class OrderForm(ModelForm):
	class Meta:
		model = Order
		fields = '__all__'
```

So we created the form as a class and we add the name of the `ModelForm` as an input. Note that under `Meta` we we need a minimum of two fields in that.	So first we want the model to be Order class, like the one from `models.py`. And the fields we want all of them in the form so we say: `__all__`. We could also say: `fields = ['customer', 'product']` just to specify these fields.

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

We need this so our form can be pre-filled.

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

So you try to delete an order you should see this now:

![image](https://user-images.githubusercontent.com/29664888/158024431-ebe01258-32c6-43d9-a7cc-a2a0a4bf01f6.png)

Lastly, in your admin page you should also say all the orders are displayed with the product name:

![image](https://user-images.githubusercontent.com/29664888/158047557-829e0d08-ebc5-4bda-b1bf-ffb31509ad3d.png)

