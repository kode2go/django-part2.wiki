Working with APIs is a crucial part to web development. A REST API (also known as RESTful API) is an application programming interface (API or web API) that conforms to the constraints of REST architectural style and allows for interaction with RESTful web services. REST stands for representational state transfer.

First install django restframework:

`pip install djangorestframework`

Then in your `settings.py` file add it to your installed apps as `'rest_framework',`

Next create a new app called `api` and create the following files in it:

- `__init__.py`
- `serializers.py`
- `urls.py`
- `views.py`

Create another app called `base` that will be used with `api`.

Now in `api/views.py` add:

```python
from rest_framework.response import Response
from rest_framework.decorators import api_view
from base.models import Item
from .serializers import ItemSerializer

@api_view(['GET'])
def getData(request):
    # person = {'name':'Dennis', 'age':28}
    items = Item.objects.all()
    serializer = ItemSerializer(items, many=True)
    # return Response(person)
    return Response(serializer.data)


# endpoints

@api_view(['POST'])
def addItem(request):
    serializers = ItemSerializer(data=request.data)
    if serializers.is_valid():
        serializers.save()

    return Response(serializers.data)
```

In `api/serializers.py` add:

```python
from rest_framework import serializers
from base.models import Item

class ItemSerializer(serializers.ModelSerializer):
    class Meta:
        model = Item
        fields = '__all__'
```

In `api/urls.py` add:

```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.getData),
    path('add/', views.addItem),
]

```

In you main project add this to the url paths: `path('',include('api.urls'))`

In `base/models.py` add:

```python
from django.db import models

# Create your models here.
class Item(models.Model):
    name = models.CharField(max_length=200)
    created = models.DateTimeField(auto_now_add=True)
```

Then do a `makemigrations` and `migrate`.

Then open up a shell or admin page and add a few items to the base model:

![image](https://user-images.githubusercontent.com/29664888/158056201-53b1641d-fbed-4863-9ce8-c61406033e1c.png)

Check that you can access the endpoint using the urls `localhost` and `localhast/additem`.

