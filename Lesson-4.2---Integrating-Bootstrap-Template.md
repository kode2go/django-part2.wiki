Now you must have seen that our site we created from lesson 2, is very basic. And we actually want something that looks like this:

https://technext.github.io/fruitkha/index.html

So this site is a free template website that is only made up of HTML, CSS, JS and images. It is not actually a site that works, we need Django to do that for us. This is what you will do in the real world, you won't be designing the HTML pages from scratch you will most likely use a template. So in this lesson we are going to focus on how to integrate this template into our Django project.

So we are going to follow the same steps as in Lesson 2.1 and 2.2, just with a few changes:

## Let's get started!

1. Create a new Django project called `fruitstore`:

```python
django-admin startproject fruitstore
```

2. Do a migrate:

```python
python manage.py migrate
```

3. Now create an app called `store`:

```python
python manage.py startapp store
```

4. In `settings.py`


4.1 Add `import os` at the top of the file:

```python
import os
```

4.2 Add `store` to INSTALLED_APPS: 

```python 
INSTALLED_APPS =
[... 'store',]
```

4.3 At the bottom of the file add:

```python
STATIC_URL = '/static/'
STATICFILES_DIRS = [ os.path.join(BASE_DIR,'static')]
STATIC_ROOT = os.path.join(BASE_DIR, 'staticfiles')
```

5. Now go to `store/views.py` file and add the following:

```python
from django.shortcuts import render

# Create your views here.
def store(request):
    context = {}
    return render(request, 'store/index_shop.html', context)

def cart(request):
    context = {}
    return render(request, 'store/cart.html', context)

def contact(request):
    context = {}
    return render(request, 'store/contact.html', context)
```

5. In `fruitstore/urls.py` updated with:

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('store.urls')),
]

```

6. Create a new `urls.py` file in the `store` app and add the following to the file:

```python
from django.urls import path

from . import views

urlpatterns = [
    # path('', views.home, name='home'),
    path('', views.store, name='store'),
    path('cart/', views.cart, name='cart'),
    path('contact/', views.contact, name='contact'),
]

```

7. Create a `static` folder in the same directory as `manage.py`

8. Download these files and copy past it into the `static` folder;


