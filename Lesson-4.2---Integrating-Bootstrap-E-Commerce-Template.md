This lesson has been replaced with this which is easier to use:

https://github.com/kode2go/django/wiki/Lesson-2.1---Integrate-HTML-Template-into-Django

You can still carry on to do this lesson if you want to use this template HTML site specifically.

Now you must have seen that our site we created from lesson 2, is very basic. And we actually want something that looks like this:

![image](https://user-images.githubusercontent.com/29664888/158123425-535ecb77-7d0d-48ef-af78-57ccbf7e9d53.png)

Here is the link to a live template of the site:

https://technext.github.io/fruitkha/index.html

So this site is a free template website that is only made up of HTML, CSS, JS and images. It is not actually a site that works, we need Django to do that for us. This is what you will do in the real world, you won't be designing the HTML pages from scratch you will most likely use a template. So in this lesson we are going to focus on how to integrate this template into our Django project.

So we are going to follow the same steps as in Lesson 2.1 and 2.2, just with a few changes:

## Building your first e-commerce site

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

8. Download and extract this [folder](https://github.com/kode2go/django-part2/blob/main/templates/fruitstore/assets.zip) and copy and paste the folder `assets` into the `static` folder.

9. In the `store` app folder, create another folder called `templates`. 

10. Download and extract this [folder](https://github.com/kode2go/django-part2/blob/main/templates/fruitstore/store.zip) and copy and paste the folder `store` in into the `store/templates/` folder.

11. Run your server and you should see this in your browser when you go to the url `http://127.0.0.1:8000/`:

![image](https://user-images.githubusercontent.com/29664888/158123425-535ecb77-7d0d-48ef-af78-57ccbf7e9d53.png)

Explore the website. Not all the links have been created yet, so only the following menu items can be selected without giving an error:

![image](https://user-images.githubusercontent.com/29664888/158123692-bc379778-376b-43e9-84d1-eacfaf807bac.png)

You can also add items to your cart:

![image](https://user-images.githubusercontent.com/29664888/158123751-ee189834-8c38-44cc-b1ef-4a092084fc8e.png)

Enjoy!

The full working project can be found here:
https://github.com/kode2go/django-part2/blob/main/fruitstore_4.2.zip

## Side note

The original HTML bootstrap template can be found here [here](https://themewagon.com/themes/free-html5-bootstrap-4-ecommerce-website-template-frutika/) . Only three of the HTML pages were used to simplify the project, you may add the rest if you need to. Also the links to the static files needed to be updated with the Django file structure. So for example a short snippet of what changed in the HTML files were the css, JS and image links and were updated from:

![image](https://user-images.githubusercontent.com/29664888/158124880-94869207-e5de-4e72-9c6e-30c1ed0b7401.png)

to:

![image](https://user-images.githubusercontent.com/29664888/158125408-94b1c796-8383-4984-8604-e72123ac2ddb.png)






