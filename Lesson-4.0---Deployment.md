# Introduction

This section will cover various ways to deploy a Django website. Up to this point we have done local deployment on our own PC. Now we are going to taking one step further and look at ways to deploy it as a live site. To do this there are sites that make it quite easy and for free. For example, heroku and pythonanywhere - we will get to this. Ultimately, you need to get a hosting server that you can get ssh access to. Before we get into though let us first transition to doing this on a local ubuntu virtual machine (VM). We will also be learning about web servers and services required to deploy a Django website.

# Deploy to Local Ubuntu VM

I am assuming you know how to setup a vm of ubuntu. We will use vmware and an ubuntu machine. Open a terminal and do the following:

## Basic Update and Install Required Files:

```
    sudo apt update
```

Install required files:

```
    sudo apt install python3-pip python3-dev libpq-dev postgresql postgresql-contrib nginx curl
```

## Create the PostgreSQL Database and User

In this step, you’ll create a database and database user for your Django application with PostgreSQL, also known as `Postgres.`

By default, Postgres uses an authentication scheme called peer authentication for local connections. This means that if the user’s operating system username matches a valid Postgres username, that user can login with no further authentication.

During the Postgres installation, an operating system user named postgres was created to correspond to the postgres PostgreSQL administrative user. You need to use this user to perform administrative tasks. Log in to an interactive Postgres session by using sudo and pass in the username with the -u option:

```
sudo -u postgres psql
```

In the shell:

![image](https://user-images.githubusercontent.com/29664888/158419713-b049805a-8e77-457c-a26b-da1418f21e1c.png)

You’ll receive a PostgreSQL prompt where you can set up your requirements. First, create a database for your project. 
Every Postgres statement must end with a semicolon. Make sure that your command ends with one if you are experiencing issues.

```
CREATE DATABASE myproject;
```

Next, create a database user for your project and select a secure password:
```
CREATE USER myprojectuser WITH PASSWORD 'password';
```

After, modify a few of the connection parameters for the user you created. This will speed up database operations so that the correct values do not have to be queried and set each time a connection is established.

Set the default encoding to UTF-8, which Django expects:

```
ALTER ROLE myprojectuser SET client_encoding TO 'utf8';
```

Then set the default transaction isolation scheme to read committed to block reads from uncommitted transactions:

```
ALTER ROLE myprojectuser SET default_transaction_isolation TO 'read committed';
```

Since your Django projects will be set to use UTC by default, set the relevant timezone:

```
ALTER ROLE myprojectuser SET timezone TO 'UTC';
```

These are all recommendations from the Django project.

Now give your new user access to administer your new database:

```
GRANT ALL PRIVILEGES ON DATABASE myproject TO myprojectuser;
```

When you are finished, exit out of the PostgreSQL prompt by running the following:

```
\q
```

Postgres is now successfully set up so that Django can connect to and manage its database information.

## Create a Python Virtual Environment for your Project

Now that you have your database, you can begin getting the rest of your project requirements ready. This entails installing your Python requirements within a virtual environment for more efficient management. Installing Django into a virtual environment specific to your project will allow your projects and their requirements to be handled separately.

To do this, you’ll need access to the virtualenv command. Start by installing this with pip.

If you’re using Python 3, upgrade pip:

```
sudo -H pip3 install --upgrade pip
```

Then install the package:

```
sudo -H pip3 install virtualenv
```

With virtualenv installed, you can begin forming your project. First create the directory where you can keep your project files. Here we’ll name it myproject, feel free to name it whatever you prefer:

```
mkdir ~/myproject
```

Move to the directory:

```
cd ~/myproject
```

Within the project directory, create a Python virtual environment:

```
virtualenv myprojectenv
```

This will create a directory called myprojectenv within your myproject directory. Inside, it will install a local version of Python and a local version of pip. You can use this to install and configure an isolated Python environment for your project.
But before installing your project’s Python requirements, you need to activate the virtual environment:

```
source myprojectenv/bin/activate
```
Your prompt should change to indicate that you are now operating within a Python virtual environment.

Note: When the virtual environment is activated (when your prompt has (myprojectenv) preceding it), use pip instead of pip3, even if you are using Python 3. The virtual environment’s copy of the tool is always named pip, regardless of the Python version.

With your virtual environment active, install Django, Gunicorn, and the psycopg2 PostgreSQL adaptor with the local instance of pip:

```
pip install django gunicorn psycopg2
```

Now you have all of the software needed to start a Django project.

## Create and Configure a New Django Project

With your Python components installed, now you can create the actual Django project files. Since you already have a project directory, tell Django to install the files here. It will create a second level directory with the actual code, which is normal, and place a management script in this directory. This is important because you’re defining the directory explicitly instead of allowing Django to make decisions relative to your current directory:

```
django-admin.py startproject myproject ~/myproject
```

At this point, your project directory (~/myprojectdir in this case) will have the following content:

* ~/myproject/manage.py: A Django project management script.
* ~/myproject/myproject/: The Django project package. This will contain the __init__.py, settings.py, urls.py, and wsgi.py files.
* ~/myproject/myprojectenv/: The virtual environment directory you created earlier.

The next thing to do with your newly created project files is adjust the settings. Open the settings file in your preferred text editor. Here we’ll use nano:

```
nano ~/myproject/myproject/settings.py
```

Update:
```
...
ALLOWED_HOSTS = ['your_server_domain_or_IP', 'second_domain_or_IP', . . .]
...


. . .

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'myproject',
        'USER': 'myprojectuser',
        'PASSWORD': 'password',
        'HOST': 'localhost',
        'PORT': '',
    }
}

. . .

. . .

STATIC_URL = '/static/'
STATIC_ROOT = os.path.join(BASE_DIR, 'static/')
```

### Complete Initial Project Setup

```
~/myproject/manage.py makemigrations
~/myproject/manage.py migrate
~/myproject/manage.py createsuperuser
~/myproject/manage.py collectstatic
sudo ufw allow 8000
~/myproject/manage.py runserver 0.0.0.0:8000


```

Then go to `http://server_domain_or_IP:8000`

### Testing Gunicorn’s Ability to Serve the Project

```
cd ~/myproject
gunicorn --bind 0.0.0.0:8000 myproject.wsgi
deactivate

```

## Create a Gunicorn systemd Service File

```
sudo nano /etc/systemd/system/gunicorn.service

...
[Unit]
Description=gunicorn daemon
After=network.target

[Service]
User=sammy
Group=www-data
WorkingDirectory=/home/sammy/myproject
ExecStart=/home/sammy/myproject/myprojectenv/bin/gunicorn --access-logfile - --workers 3 --bind unix:/home/sammy/myproject/myproject.sock myproject.wsgi:application

[Install]
WantedBy=multi-user.target


```

Then

```
sudo systemctl start gunicorn
sudo systemctl enable gunicorn

```

### Check for the Gunicorn Socket File

```
sudo systemctl status gunicorn
ls /home/sammy/myproject
sudo journalctl -u gunicorn
sudo systemctl daemon-reload
sudo systemctl restart gunicorn


```

## Configure Nginx to Proxy Pass to Gunicorn

```
sudo nano /etc/nginx/sites-available/myproject


...
server {
    listen 80;
    server_name server_domain_or_IP;

    location = /favicon.ico { access_log off; log_not_found off; }
    location /static/ {
        root /home/sammy/myproject;
    }

    location / {
        include proxy_params;
        proxy_pass http://unix:/home/sammy/myproject/myproject.sock;
    }
}

```

Then

```
sudo ln -s /etc/nginx/sites-available/myproject /etc/nginx/sites-enabled
sudo nginx -t
sudo systemctl restart nginx
sudo ufw delete allow 8000
sudo ufw allow 'Nginx Full'


```

## Deployment Tips

https://django.readthedocs.io/en/stable/howto/deployment/checklist.html

https://www.webforefront.com/django/configuredjangosettings.html

https://www.tek-tools.com/cloud/best-practices-and-tips-for-django-logging



https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-18-04