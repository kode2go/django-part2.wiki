# Creating Apps
If you were able to get through lesson 1 then you have a good idea about how to create a basic Django website. Now we are going to go into more detailed aspects of Django. For that we need to create Apps. 

## What are Apps?

Apps are like sub projects of you main project. It is THE way to develop Django websites effectively. We will also look at something called the `Double folder` structure.

## Let's get started!
In your main project file where `manage.py` is located let us create an app called `accounts`:

`python manage.py startapp accounts`

![image](https://user-images.githubusercontent.com/29664888/157600774-55b0bc60-6f16-4eb3-b79c-3a68fc9b004c.png)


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

Now because we will be editing a few files all the time let use an IDE, namely Spyder. You can use anyone you are comfortable with.
So let us first open up Spyder and navigate to the main project file. Then open up the `settings.py` file. It is located in `myshop\myshop\settings.py`:

![image](https://user-images.githubusercontent.com/29664888/157601517-d555ed90-3164-4007-87a6-2c79d904556e.png)


So now, let us tell the Django project `myshop` about new app in the `settings.py` file by adding the following: 

```python INSTALLED_APPS =
[... 'accounts',]
```

![image](https://user-images.githubusercontent.com/29664888/157601780-8ae7cf44-3910-4289-abdb-884d5b31f9f8.png)


Now go to `accounts/views.py` file and add the following:

```python
from django.http import HttpResponse


def index(request):
    return HttpResponse("Hello, world. You're at the accounts index.")
```

![image](https://user-images.githubusercontent.com/29664888/157601969-a8c87ea9-a3a2-4018-babb-710eaa2e81e1.png)


Next, create a file called accounts/urls.py 

![image](https://user-images.githubusercontent.com/29664888/157602047-7b5c044b-5cf8-4b1e-bb51-2ee52ed51356.png)

and add the following code:

```python
from django.urls import path

from . import views

urlpatterns = [
    path('', views.index, name='index'),
]
```

![image](https://user-images.githubusercontent.com/29664888/157602166-b61bc9e2-04d5-48c9-b2bf-f6c321801db8.png)


Now go to `myshop/urls.py` and update code so it looks like:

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

![image](https://user-images.githubusercontent.com/29664888/157602404-aa8e1574-5e88-4f4b-a411-a8e099069784.png)


Now run your server at localhost:8000/accounts to check if you setup everything correctly:

![image](https://user-images.githubusercontent.com/29664888/157602592-41c5b2c5-3028-4d08-a40d-6b74d21a5413.png)

![image](https://user-images.githubusercontent.com/29664888/157602637-875bbf74-8b05-47ce-bcce-ede2fdae922d.png)


If you see "Hello, world. You're at the accounts app." then you have set things up correctly and we
can go to the last few steps. The next step is to update `accounts/views.py` to generate a proper html like this:

```python
from django.shortcuts import render
# Create your views here.
from django.http import HttpResponse

def index(request):
    return render(request, 'accounts/index.html')
    # return HttpResponse("Hello, world. You're at the polls index.")

```

![image](https://user-images.githubusercontent.com/29664888/157602895-8b29c38f-525a-4b88-a3da-9cb84dc735bd.png)


Now we need to create the location of the html, this is where the `double folder` structure comes in.
Under accounts, create a folder called templates, then under that create a folder called accounts
![image](https://user-images.githubusercontent.com/29664888/157603002-454299a0-6b70-40cf-b8ca-16d7e7f3fb0e.png)


 and then an html file called index.html:

![image](https://user-images.githubusercontent.com/29664888/157603121-f2ce1ae3-df3c-4f60-9928-0cd3e0bb3160.png)

`accounts/templates/accounts/index.html`

In the html file add the following:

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

![image](https://user-images.githubusercontent.com/29664888/157603253-4424ff4b-3621-4385-bb96-855d7964db6b.png)

Now restart (stop and start) the server and run your server at localhost:8000/accounts to check if you see the heading `Index Heading`. If so you are all ready to go!

![image](https://user-images.githubusercontent.com/29664888/157603819-a670746a-d765-4a9e-894a-74c51d35871e.png)

Note, when you are adding new files and code python code it is best to start and stop the server. Usually, simply html changes you can just refresh the webpage without restarting the server. 

Now create a folder called /static/images/, you will need to do this in the windows explorer option in Spyder by clicking on the `Open File` icon:

![image](https://user-images.githubusercontent.com/29664888/157606192-6af63d1b-6240-48a5-8ecf-92c29bc1d9d1.png)

 so your folder structure looks like:

```python
.../myshop/
- manage.py

- db.sqlite3

- static/images/

- projname/

  - wsgi.py

  - urls.py

  - settings.py

  - asgi.py
```

![image](https://user-images.githubusercontent.com/29664888/157604777-48619af7-22de-4788-aa90-ee8c70a757f0.png)


Add `<img src="/static/images/map.jpg" style="width:100%"> ` in your `html`:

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

Download this image below by right-clicking and saving it as map.jpg and put it inside the folder `/static/images`:

![image](https://user-images.githubusercontent.com/29664888/157604946-f3feb9b2-a6f8-4bc7-b6ee-490a929168a4.png)

At the top of your `settings.py` add the following:

```python
import os
```

![image](https://user-images.githubusercontent.com/29664888/157606512-b6d723c4-776e-4937-875a-2587fe865ca1.png)


At the bottom your `settings.py` add the following:

```python
STATICFILES_DIRS = [ os.path.join(BASE_DIR,'static')]
MEDIA_URL = '/images/' 
```

![image](https://user-images.githubusercontent.com/29664888/157606561-f82b780a-867c-4f83-a9c3-220e06a6c258.png)

You will notice that anytime you make a change to python files Django, notices it and restarts the server so you don't have to:

![image](https://user-images.githubusercontent.com/29664888/157606764-a416be4d-5d74-4add-a109-090a3610c244.png)

Now go back to you browser, refresh it and you should see the following:

![image](https://user-images.githubusercontent.com/29664888/157606898-50aad01c-781f-4bd1-bf5b-bc5f2c26bfa5.png)

***

Well done! On to the next lesson [lesson 2.3](https://github.com/kode2go/django-part2/wiki/Lesson-2.3---Building-MyShop-Site)