# Getting Setup

See code repo: https://github.com/kode2go/django-part2/tree/main/Lesson3.5

Reference: https://codeburst.io/create-a-django-api-in-under-20-minutes-2a082a60f6f3

```
python venv myvenv
pip install Django
django-admin startproject notable_django
cd notable_django
pip install django-tastypie
python manage.py startapp api
```

Add `api` to `INSTALLED_APPS` in `settings.py`.

Create a new model in `api/models.py`:

```python
class Note(models.Model):
    title = models.CharField(max_length=200)
    body = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return '%s %s' % (self.title, self.body)
```

Do:

```
python manage.py makemigrations
python manage.py migrate
```

Create a superuser, run the server and add some notes in the admin dashboard.

# Create API

In the `api` app folder add a file called `resources.py` with :

```python
from tastypie.resources import ModelResource
from api.models import Note

class NoteResource(ModelResource):
    class Meta:
        queryset = Note.objects.all()
        resource_name = 'note'
```

Add the url to `notable_django/urls.py`:

```python
from django.contrib import admin
from django.urls import path, include
from api.resources import NoteResource

note_resource = NoteResource()

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api_ep/', include(note_resource.urls)),

]
```



Now run your server and view what is at the url: 

`http://127.0.0.1:8000/api_ep/note/`

![image](https://user-images.githubusercontent.com/29664888/172407413-e5481747-fb1c-4a09-9805-cd2373742b10.png)

and at `http://127.0.0.1:8000/api_ep/note/1/`

![image](https://user-images.githubusercontent.com/29664888/172407465-d845798b-6bc7-43ca-bc8e-4a10ca1dec30.png)

# Connect to API Endpoint With CURL

You can also get it via `curl`:

```
$ curl -i -X GET http://127.0.0.1:8000/api_ep/note/1/ 
```

![image](https://user-images.githubusercontent.com/29664888/172408005-c51cffc9-40da-4fca-918b-5478e8af2d5c.png)


```
$ curl -i -X GET http://127.0.0.1:8000/api_ep/note/  
```

![image](https://user-images.githubusercontent.com/29664888/172408082-685d50ee-7220-4f17-b696-fd37305fb52d.png)


And for post:

```
$ curl -i -X POST -H 'Content-Type: application/json' -d '{"title": "N2", "body": "b2"}' http://127.0.0.1:8000/api_ep/note/
```

![image](https://user-images.githubusercontent.com/29664888/172408201-f8cfa10b-98fb-4548-a38f-af4b03c4ff21.png)

# Connect to API Endpoint With Python Script

Ref: https://www.geeksforgeeks.org/get-post-requests-using-python/

```python
import urllib.request
# import urllib library
from urllib.request import urlopen
import json
from time import gmtime, strftime
from datetime import datetime, timedelta
from csv import reader
import requests

# store the response of URL
response = urlopen('http://127.0.0.1:8000/api_ep/note/')
print(response)
  
# storing the JSON response 
# from url in data
data_json = json.loads(response.read())
  
# print the json response
print(data_json)

headers = {
    'Content-Type': 'application/json',
    # 'Accept': 'application/json',
}

url = 'http://127.0.0.1:8000/api_ep/note/'
myobj = '{"title": "N3", "body": "b321"}'

res = requests.post(url,headers=headers, data = myobj)

print(res)

```

Reference: https://github.com/kode2go/api2go/blob/main/django_api01.md

# Parsing JSON Data:

https://towardsdatascience.com/json-and-apis-with-python-fba329ef6ef0

