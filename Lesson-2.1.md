## Lesson 1: Environment Setup

### Install Anaconda

This the recommended method as Anaconda does a lot for you like installing Python and other useful packages that we will need. It also sets up a virtual environment quite easily using the Anaconda Navigator. So first off go ahead and install it, it works on all operating systems:

https://www.anaconda.com/products/individual

Once that is installed, open the Anaconda Navigator ans select the `CMD.exe prompt` option:

![image](https://user-images.githubusercontent.com/29664888/154470105-39550ad4-7a25-4448-88ba-35e0f03e7272.png)

This opens a command prompt in a virtual environment which is always recommended with Django projects.

Check that Django is installed by inputting the following `pip install django`, if it is already installed it will state that.

Now go to the directory using 'cd DIRECTORY_NAME' where you want to save your project for example `(base) C:\Users\IEUser\Documents>` and then create our new Django project with by typing the following in the console:

`django-admin startproject myshop`

This will create the following folder structure:

```python
.../myshop/
- manage.py

- myshop/

  - wsgi.py

  - urls.py

  - settings.py

  - asgi.py
```

We are only going to be using the `urls.py` and `settings.py` files for now to get started!

Start the django server now by entering the following in your PS:

`python manage.py runserver`

Now go to your browser and enter the following IP address `http://127.0.0.1:8000/` or `localhost:8000/` and you should see the following:

![image](https://user-images.githubusercontent.com/63326895/111280779-e30b5180-8644-11eb-8e85-02bdefce0735.png)

Create a superuser/admin by first setting up the default sqlite database by entering the following in your command prompt:

`python manage.py migrate`

Once you do this a new file called `db.sqlite3` should be added. This file is your default database, note you do not need to do `makemigrations` yet.

And then create the supersuer/admin by entering the following:

`python manage.py createsuperuser`

***

That is all for this lesson you Django environment is now setup. On to the next lesson.
