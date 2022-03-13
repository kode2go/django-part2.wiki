Now we come to the section where we can register users and check for authentication.

1. In `views.py` add:

```python
def registerPage(request):
    context = {}
    return render(request, 'accounts/register.html', context)

def loginPage(request):
    context = {}
    return render(request, 'accounts/login.html', context)
```

2. In `urls.py` add:

```python
    path('register/', views.registerPage, name='register'),
    path('login/', views.loginPage, name='login'),
```

3. Create two files `login.html` and `register.html` with:

```html
<h3>Register</h3>
```

and 

```html
<h3>Login</h3>
```

Check and run they pages are there

4. Now update the `registerPage` function and add the import :

```python
from django.contrib.auth.forms import UserCreationForm  
```

```python
def registerPage(request):
    form = UserCreationForm()

    if request.method == 'POST':
        form = UserCreationForm(request.POST)
        if form.is_valid():
            form.save()
            return redirect('/accounts/')
            
    context = {'form':form}
    return render(request, 'accounts/register.html', context)
```

5. Update the `register.html` page:

```html
<h3>Register</h3>

<form method="POST" action="">
	{% csrf_token %}
	{{form.as_p}}

	<input type="submit" name="Create User">

</form>
```

Test in the admin people to see if it works when you create a new user. You should see this too in the terminal

```
[29/Jul/2021 08:49:10] "POST /accounts/register/ HTTP/1.1" 200 1351
```

6. Now we want to customize the registration form so let us update `forms.py` with:

```python
from django.forms import ModelForm
from .models import Order

#User form imports
from django.contrib.auth.forms import UserCreationForm
from django import forms
from django.contrib.auth.models import User

class OrderForm(ModelForm):
	class Meta:
		model = Order
		fields = '__all__'

#User form class
class CreateUserForm(UserCreationForm):
	class Meta:
		model = User 
		fields = ['username','email','password1','password2']
```

7. Then in `views.py` we import that class and replace the standard form class with this one:

```python
from .forms import OrderForm, CreateUserForm
from .filters import OrderFilter

from django.contrib.auth.forms import UserCreationForm

...

def registerPage(request):
    form = CreateUserForm()

    if request.method == 'POST':
        form = CreateUserForm(request.POST)
        if form.is_valid():
            form.save()

    context = {'form':form}
    return render(request, 'accounts/register.html', context)
```

9. Now in `register.html` we can just render out each field of the form:

```html
<h3>Register</h3>

<form method="POST" action="">
	{% csrf_token %}
	{{form.username.label}}
	{{form.username}}

	{{form.email.label}}
	{{form.email}}

	{{form.password1.label}}
	{{form.password1}}

	{{form.password2.label}}
	{{form.password2}}


	<input type="submit" name="Create User">

</form>
```

8. Or a better way is to loop through each field in `register.html`:

```html
<h3>Register</h3>

<form method="POST" action="">
	{% csrf_token %}
	{% for field in form %}
        <p>

		{{field.label}}
		{{field}}
        </p>
	{% endfor %}

	<input type="submit" name="Create User">

</form>
```

![image](https://user-images.githubusercontent.com/29664888/158045911-0fa1aef8-cd20-4a43-ac15-4cfccde1353d.png)

![image](https://user-images.githubusercontent.com/29664888/158045924-f9f11434-dcce-4a52-8f7a-f717bd1d7de5.png)


13. Let us show a flash message (one-time message to template), in `views.py` add this import:

```python
from django.contrib import messages
```

14. Then update the `registerPage` function in `views.py`:

* Note you do not need to put messages into context *

```python
def registerPage(request):
    form = CreateUserForm()

    if request.method == 'POST':
        form = CreateUserForm(request.POST)
        if form.is_valid():
            form.save()
            user = form.cleaned_data.get('username')
            messages.success(request,'Account was created for ' + user)
            return redirect('login')

    context = {'form':form}
    return render(request, 'accounts/register.html', context)
```

15. In `login.html`, update the page with:
```html
<form method="POST" action="">
    {% csrf_token %}
    <p>
        <input type="text" name="username" placeholder="Username..." >
    </p>
    
    <p>				
        <input type="password" name="password" placeholder="Password..." >
    </p>

    <p>						
        <input class="btn login_btn" type="submit" value="Login">
    </p>

</form>


<div>
    {% for message in messages %}
        <p id="messages">{{message}}</p>
    {% endfor %}
		
    Don't have an account? <a href="{% url 'register' %}" class="ml-2">Sign Up</a>	
</div>
```

***

![image](https://user-images.githubusercontent.com/29664888/158045931-dfd94392-9f17-4411-a08d-70395c721bf7.png)

2. In `views.py` add import:
```python
from django.contrib.auth import authenticate, login, logout 
```

3. In `loginPage` update:

```python
def loginPage(request):

    if request.method == 'POST':
        username = request.POST.get('username')
        #var username comes from html <input>
        password = request.POST.get('password')
        #var password comes from html <input>
        # must add csrf_token as any data that you 'get' needs csrf_token

        user = authenticate(request, username=username, password=password)

        if user is not None:
            login(request, user)
            return redirect('home')
        else:
            messages.info(request, 'Username or Password is incorrect')
    context = {}
    return render(request, 'accounts/login.html', context)
```

4. Now let us add logout in `views.py` add under `loginUser`:

```python
def logoutUser(request):
    logout(request)
    return redirect('login')

```

5. In `urls.py` add:

```python
path('logout/', views.logoutUser, name='logout'),
```

6. In `navbar.html` add username and logout feature at the end of the code:

```html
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
    <span style="color:white" >| Hello, {{request.user}} | </span>
    <span ><a href="{% url 'logout' %}">| Logout |</a></span>
</nav>

```

![image](https://user-images.githubusercontent.com/29664888/158045809-f55759f5-1d38-4310-ba65-b1d206adcd00.png)

7. Let us restrict users, this is usually done via middleware, we will do this manually. In `views.py` add:

```python
from django.contrib.auth.decorators import login_required
```

Then under every view add:
```python
@login_required(login_url='login')
def home(request):

@login_required(login_url='login')
def products(request):

@login_required(login_url='login')
def customer(request, pk_test):

@login_required(login_url='login')
# pass in primary key of customer
def createOrder(request,pk):

@login_required(login_url='login')
def updateOrder(request, pk):

@login_required(login_url='login')
def deleteOrder(request, pk):
```

8. Now if a user is already logged in we don't want them to login again or register, so do the updates as follows:

We are just checking if user is authenticated then just redirect to home
```python
def registerPage(request):

    if request.user.is_authenticated:
        return redirect('home')
    else:   
        form = CreateUserForm()

        if request.method == 'POST':
            form = CreateUserForm(request.POST)
            if form.is_valid():
                form.save()
                user = form.cleaned_data.get('username')
                messages.success(request,'Account was created for ' + user)
                return redirect('login')

        context = {'form':form}
        return render(request, 'accounts/register.html', context)

def loginPage(request):

    if request.user.is_authenticated:
        return redirect('home')
    else: 

        if request.method == 'POST':
            username = request.POST.get('username')
            #var username comes from html <input>
            password = request.POST.get('password')
            #var password comes from html <input>
            # must add csrf_token as any data that you 'get' needs csrf_token

            user = authenticate(request, username=username, password=password)

            if user is not None:
                login(request, user)
                return redirect('home')
            else:
                messages.info(request, 'Username or Password is incorrect')

        context = {}
        return render(request, 'accounts/login.html', context)
```

It is quite useful to always check the changes to your site on the `admin` dashboard. As you can see I have added a few users:

![image](https://user-images.githubusercontent.com/29664888/158047507-871b3d9d-a39f-47ce-992b-4ea77c6be6db.png)


***

Great, we have covered a lot of content. Your website is starting to feel like a proper site!
Let us move on to the next [lesson](https://github.com/kode2go/django-part2/wiki/Lesson-3.5---User-Permissions-and-Authentication)
