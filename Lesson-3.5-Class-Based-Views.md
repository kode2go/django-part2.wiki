# Crash Course on Class Based Views (CBV)

See code repo: See code repo: https://github.com/kode2go/django-part2/tree/main/Lesson3.5

We will be doing an overview of the generic class based view you can use.

Reference from TryDjango - https://www.youtube.com/watch?v=Xeh9r0CXBmU&list=PLEsfXFp6DpzTD1BD1aWNxS2Ep06vIkaeW&index=36

# List View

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
Then go to the url of the app to see the generated class based view like - `http://127.0.0.1:8000/api/`

# Detail View

In `views.py` add a new CBV:

```python
class ArticleDetailView(DetailView):
	template_name = 'articles/article_detail.html'
	# don't actually need queryset just need it for fitlering maybe
	queryset = Article.objects.all() # appname/modelname_list.html

	# instead of using pk you can use id
	def get_object(self):
		id_ = self.kwargs.get("id")
		return get_object_or_404(Article, id=id_)
```

Update `urls.py` with so:

```python
from django.urls import path, include

from .views import (
	ArticleListView,
	ArticleDetailView
	)


app_name = 'articles'
urlpatterns = [
    path('',ArticleListView.as_view(), name='article-list'),
    path('<int:id>/',ArticleDetailView.as_view(), name='article-detail'),
]
```

And create a new file `article_detail.html`:

```html
<div>
	<h1>{{ object.title }}</h1>
	<h1>{{ object.content }}</h1>
</div>
```

Now you can run the code and you can go the url like `http://127.0.0.1:8000/api/2/` to see that specific article.

# Create View

In `views.py` add:

```python
class ArticleCreateView(CreateView):
	template_name = 'articles/article_create.html'
	form_class = ArticleModelForm
	queryset = Article.objects.all() # appname/modelname_list.html

	# can overried model reverse get_abs:
	# success_url = '/'

	def form_valid(self,form):
		print(form.cleaned_data)
		return super().form_valid(form)

	# def get_success_url(self):
	# 	return '/'
```

Create a `forms.py` file with:

```python
from django import forms

from .models import Article

class ArticleModelForm(forms.ModelForm):
	class Meta:
		model = Article
		fields = [
			'title',
			'content',
			'active',
		]
```

Now in `views.py` also add the import:

```python
from .forms import ArticleModelForm 
```

Go to `urls.py` and update:

```python
from django.urls import path, include

from .views import (
	ArticleListView,
	ArticleDetailView,
	ArticleCreateView,	
	)


app_name = 'articles'
urlpatterns = [
    path('',ArticleListView.as_view(), name='article-list'),
    path('<int:id>/',ArticleDetailView.as_view(), name='article-detail'),
    path('create/',ArticleCreateView.as_view(), name='article-create'),

]
```

And create a new html `article_create.html`:

```html
<div>
	
	<form action = '.' method='POST'>{% csrf_token %}
		{{ form.as_p }}
		<input type='submit' value='Save' />
	</form>
</div>
```

And then test with `http://127.0.0.1:8000/api/create/`

# Update View

Go to `views.py` and add - Note its similar to CreateView and uses the same html:

```python
class ArticleUpdateView(UpdateView):
	template_name = 'articles/article_create.html'
	form_class = ArticleModelForm
	queryset = Article.objects.all() # appname/modelname_list.html

	def get_object(self):
		id_ = self.kwargs.get("id")
		return get_object_or_404(Article, id=id_)

	def form_valid(self,form):
		print(form.cleaned_data)
		return super().form_valid(form)
```

Then go to `urls.py` and update:

```python
from django.urls import path, include

from .views import (
	ArticleListView,
	ArticleDetailView,
	ArticleCreateView,	
	ArticleUpdateView,
	)


app_name = 'articles'
urlpatterns = [
    path('',ArticleListView.as_view(), name='article-list'),
    path('<int:id>/',ArticleDetailView.as_view(), name='article-detail'),
    path('create/',ArticleCreateView.as_view(), name='article-create'),
    path('<int:id>/update/',ArticleUpdateView.as_view(), name='article-update'),

]

```

Then test with the url: `http://127.0.0.1:8000/api/2/update/`

# Delete View

Go to `views.py` and add:

```python
class ArticleDeleteView(DeleteView):
	template_name = 'articles/article_delete.html'
	# don't actually need queryset just need it for fitlering maybe
	queryset = Article.objects.all() # appname/modelname_list.html

	# not can't use get_abs_url as it will be deleted

	def get_success_url(self):
		return reverse('articles:article-list')

	def get_object(self):
		id_ = self.kwargs.get("id")
		return get_object_or_404(Article, id=id_)
```

Go to `urls.py` and update:

```python
from django.urls import path, include

from .views import (
	ArticleListView,
	ArticleDetailView,
	ArticleCreateView,	
	ArticleUpdateView,
	ArticleDeleteView,

	)


app_name = 'articles'
urlpatterns = [
    path('',ArticleListView.as_view(), name='article-list'),
    path('<int:id>/',ArticleDetailView.as_view(), name='article-detail'),
    path('create/',ArticleCreateView.as_view(), name='article-create'),
    path('<int:id>/update/',ArticleUpdateView.as_view(), name='article-update'),
    path('<int:id>/delete/',ArticleDeleteView.as_view(), name='article-delete'),

]
```

Then create a new new html: `article_delete`:

```html
<div>
	
	<form action = '.' method='POST'>{% csrf_token %}
		<p>Do you want to delete "{{ object.title }}"?</p>
		<input type='submit' value='Yes' />
		<a href='../'>Cancel</a>
	</form>
</div>
```

And test with a url: `http://127.0.0.1:8000/api/2/delete/`