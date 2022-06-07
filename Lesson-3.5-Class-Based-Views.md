# Crash Course on Class Based Views (CBV) - List View

In an app create a model called `Article` with the import `reverse`:

```python
from django.urls import reverse

class Article(models.Model):
    # id = pk
    title = models.CharField(max_length=200)
    content = models.TextField()
    active = models.BooleanField(default=True)

    # get_abs is part of create and update view
    def get_absolute_url(self):
        return reverse("articles:article-detail", kwargs={"id": self.id})
```

Then in `views.py` add the following imports:

```python
from django.shortcuts import render, get_object_or_404
from django.urls import reverse

from django.views import View

# Create your views here.
from django.views.generic import (
	CreateView,
	DetailView,
	ListView,
	UpdateView,
	DeleteView
	)

from .models import Article
```

Now start with the first generic CBV - `ListView` and add the following to list articles:

```python
class ArticleListView(ListView):
	template_name = 'articles/article_list.html'
	queryset = Article.objects.all() # appname/modelname_list.html
```

Create a folder called `templates/articles` and the `article_list.html`:

```html
<h1> My CBV </h1>

<div>
	{% for instance in object_list %}
		<p>{{ instance.id }} <a href='{{ instance.get_absolute_url }}'>{{ instance.title }}</p>
	{% endfor  %}
</div>
```

Then in `app/urls.py` update with:

```python
from django.urls import path

from .views import (
	ArticleListView,
	)


app_name = 'articles'
urlpatterns = [
    path('',ArticleListView.as_view(), name='article-list'),

]
```

Then do `makemigrations`, `migrate` for your new model and add some articles in the `admin` dashboard.
Then go to the url of the app to see the generated class based view.

# 