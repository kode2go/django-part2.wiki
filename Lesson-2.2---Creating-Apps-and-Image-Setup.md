# Creating Apps
If you were able to get through lesson 1 then you have a good idea about how to create a basic Django website. Now we are going to go into more detailed aspects of Django. For that we need to create Apps. 

## What are Apps?

Apps are like sub projects of you main project. It is THE way to develop Django websites effectively. We will also look at something called the `Double folder` structure.

## Let's get started!
So we are going to follow a similar strategy to what was done in lesson 1, with a few changes.

We will be using Windows 10 and the Powershell (PS) to setup the Django environment. We are assuming you have Python 3.6 and later installed.

Go to your terminal and install Django using the following steps:

0. Install django:
 
`pip install django`

1. Check now that django is installed by entering the following in PS:

`django-admin`

2. In PS go to folder location you want project to be stored, then create the project by entering the following code:

`django-admin startproject projname`

This will create the following folder structure:

```python
.../projname/
- manage.py

- projname/

  - wsgi.py

  - urls.py

  - settings.py

  - asgi.py
```

3. Start the server now by entering the following in your PS:

`python .\manage.py runserver`

> Note in the windows command line prompt you use `python manage.py runserver` but in PS there is `.\` required before manage.py.

4. Create a superuser/admin by first setting up the default sqlite database by entering the following in your PS:

`python .\manage.py migrate`

Once you do this a new file called `db.sqlite3` should be added. This file is your default database.

And then create the supersuer/admin by entering the following:

`python .\manage.py createsuperuser`

5. Now we are going create an app called `accounts`:

`python manage.py startapp accounts`

You should have a directory called accounts that looks like:

```
accounts/
    __init__.py
    admin.py
    apps.py
    migrations/
        __init__.py
    models.py
    tests.py
    views.py
```

6. Tell the project about new app in settings.py add the following: 

```python INSTALLED_APPS =
[... 'accounts',]
```

7. Now go to accounts/views.py and add the following:

```python
from django.http import HttpResponse


def index(request):
    return HttpResponse("Hello, world. You're at the accounts index.")
```

8. Next, create a file called accounts/urls.py and add the following code:

```python
from django.urls import path

from . import views

urlpatterns = [
    path('', views.index, name='index'),
]
```

9. Now go to projname/urls.py and update code so it looks like:

- we added include as an import
- we added a new path to the accounts app

```python
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path('accounts/', include('accounts.urls')),
    path('admin/', admin.site.urls),
]
```

Now run your server at localhost:8000/accounts to check if you setup everything correctly

10. If you see "Hello, world. You're at the accounts index." then you have set things up correctly and we
can go to the last few steps. The next step is to update accounts/views.py `render` a proper html like this:

```python
from django.shortcuts import render
# Create your views here.
from django.http import HttpResponse

def index(request):
    return render(request, 'accounts/index.html')
    # return HttpResponse("Hello, world. You're at the polls index.")

```

11. Now we need to create the location of the html, this is where the `double folder` structure comes in.
Under accounts, create a folder called templates, then under that create a folder called accounts and then an html file called index.html:
accounts/templates/accounts/index.html

12. In the html file add the following:

```html
<!DOCTYPE html>
<html>
<head>
	<title> Index Title </title>
</head>
<body>

    <h1> Index Heading </h1>

</body>
</html>
```



Now restart the server and run your server at localhost:8000/accounts to check if you see the heading `Index Heading`. If so you are all ready to go!

12. Now create a folder called /static/images/ so your folder structure looks like:

```python
.../projname/
- manage.py

- db.sqlite3

- static/images/

- projname/

  - wsgi.py

  - urls.py

  - settings.py

  - asgi.py
```

13. Add `<img src="/static/images/map.jpg" style="width:100%"> ` in your `html`:

```html
<!DOCTYPE html>
<html>
<head>
	<title> Index Title </title>
</head>
<body>

    <h1> Index Heading </h1>

    <img src="/static/images/map.jpg" style="width:100%">

</body>
</html>
```

14. At the top of your `settings.py` add the following:

```python
import os
```

15. At the bottom your `settings.py` add the following:

```python
STATICFILES_DIRS = [ os.path.join(BASE_DIR,'static')]
MEDIA_URL = '/images/' 
```



***