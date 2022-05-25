## Environment Setup

### Install Anaconda

This the recommended method as Anaconda does a lot for you like installing Python and other useful packages that we will need. It also sets up a virtual environment quite easily using the Anaconda Navigator. So first off go ahead and install it, it works on all operating systems:

https://www.anaconda.com/products/individual

Once that is installed, open the Anaconda Navigator ans select the `CMD.exe prompt` option:

![image](https://user-images.githubusercontent.com/29664888/154470105-39550ad4-7a25-4448-88ba-35e0f03e7272.png)

This opens a command prompt in a virtual environment which is always recommended with Django projects.

Check that Django is installed by inputting the following `pip install django`, if it is already installed it will state that.

Now go to the directory using `cd DIRECTORY_NAME` where you want to save your project for example `(base) C:\Users\IEUser\Documents>` and then create our new Django project with by typing the following in the console:

`django-admin startproject myshop`

So you should have done this so far:

![image](https://user-images.githubusercontent.com/29664888/157597297-a382342a-9bc1-4d5a-b0c8-a2af05b18dd7.png)

Now go to that folder and view the contents of the folder:

![image](https://user-images.githubusercontent.com/29664888/157597360-91dc9751-cd0d-4915-a0f9-d90d69205185.png)

Then `cd` into `myshop` again to see:

![image](https://user-images.githubusercontent.com/29664888/157597532-24d676ad-68fd-4b7e-a366-d50ab5d0333e.png)


The full folder structure is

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

Now go back to the parent directory `myshop` as we want to use the `manage.py` file that runs the server:

![image](https://user-images.githubusercontent.com/29664888/157597711-8b300d9d-cecd-4ec5-bd8a-a53c656b20e3.png)

Start the Django server now by entering the following in your PS:

`python manage.py runserver`

![image](https://user-images.githubusercontent.com/29664888/157597801-005cf10b-d9dd-4ab7-8a33-76a5d31f5d12.png)


Now go to your browser and enter the following IP address `http://127.0.0.1:8000/` or `localhost:8000/` and you should see the following:

![image](https://user-images.githubusercontent.com/29664888/157597936-b98ba792-cb7a-4be9-87b3-222bbb2acba6.png)

Now there are various ways to stop the server when you are in a console, on windows command line use `Ctrl + Break` ( you may need to use your function key to get break as well). 

![image](https://user-images.githubusercontent.com/29664888/157599186-6f687661-1b03-4f3f-80a5-49fa829a6178.png)

Linux and MacOS will use the default `Ctrl + C` stop your server by pressing `Ctrl+c`

![image](https://user-images.githubusercontent.com/29664888/157598085-d10b85f1-26e5-41c9-866b-f28acb1ba3a1.png)

Stop the server:

![image](https://user-images.githubusercontent.com/29664888/157600101-dc139940-4a04-4a41-bac4-ab09e1dfb5b0.png)

Now let us setup our default sqlite database by entering the following in your command prompt:

`python manage.py migrate`

![image](https://user-images.githubusercontent.com/29664888/157599716-633dc851-25bb-451f-b56a-a4c7a0898a2e.png)

You will notice the text in read stating you have `unapplied migrations` should have disappeared. 

Once you do this a new file called `db.sqlite3` should be added. This file is your default database, if you are familiar with Django you do not need to do `makemigrations` yet.

Next, create the supersuer/admin by entering the following command and input the requirements:

`python manage.py createsuperuser`

![image](https://user-images.githubusercontent.com/29664888/157599991-54775abf-cbe9-4d11-9664-eae0bf72465b.png)

## Run Multiple Local Django Servers

Please note that runserver command is only meant to ease developing your site with Django. In development you can run development server like:

```
python manage.py runserver 127.0.0.1:8000
python manage.py runserver 127.0.0.2:8001
```
***

That is all for this lesson you Django environment is now setup. On to the next lesson [Lesson 2.2](https://github.com/kode2go/django-part2/wiki/Lesson-2.2---Creating-Apps-and-Image-Setup)
