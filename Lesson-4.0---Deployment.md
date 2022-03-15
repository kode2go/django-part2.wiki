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

Start by locating the ALLOWED_HOSTS directive. This defines a list of the server’s addresses or domain names that may be used to connect to the Django instance. Any incoming requests with a Host header not on this list will raise an exception. Django requires that you set this to prevent a certain class of security vulnerability.

In the square brackets, list the IP addresses or domain names that are associated with your Django server. Each item should be listed in quotations with entries separated by a comma. If you prefer requests for an entire domain and any subdomains, prepend a period to the beginning of the entry. In the following snippet, there are a few commented out examples used to demonstrate:

Update to :
```

#ALLOWED_HOSTS = ['your_server_domain_or_IP', 'second_domain_or_IP', . . .]
ALLOWED_HOSTS = ['localhost','127.0.0.1']

```

![image](https://user-images.githubusercontent.com/29664888/158422281-f15f64d0-fab4-4163-9b27-10e9d1211da8.png)

Next, find the section that configures database access. It will start with DATABASES. The configuration in the file is for a SQLite database. Since you already created a PostgreSQL database for your project, you’ll need to adjust these settings.

Update the settings with your PostgreSQL database information. Then tell Django to use the psycopg2 adaptor you installed with pip. You also need to provide the database name, the username of the database user you just created, the database user’s password, and specify that the database can be found on the local computer. You can leave the PORT setting as an empty string:

```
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


```

![image](https://user-images.githubusercontent.com/29664888/158422615-2b3df913-fd19-43a4-8b2d-ad6f52be19a8.png)

Next, go toward the end of the file and add a setting indicating where the static files should be placed. This is necessary so that Nginx can handle requests for these items. The following line tells Django to place them in a directory called static in the base project directory:

```
STATIC_URL = '/static/'
import os
STATIC_ROOT = os.path.join(BASE_DIR, 'static/')
```

![image](https://user-images.githubusercontent.com/29664888/158422885-98f629e8-0d3b-4328-9fc4-d41e16b42c0e.png)

Save and close the file when you are finished. If you’re using nano, you can do this by pressing CTRL + X then Y and ENTER.


### Complete Initial Project Setup

The next step will be migrating the initial database schema to your PostgreSQL database using the following management script:

```
~/myproject/manage.py makemigrations
```

```
~/myproject/manage.py migrate
```

Create an administrative user for the project:

```
~/myproject/manage.py createsuperuser
```

You will have to select a username, provide an email address, and choose then confirm a password.

Collect all of the static content into the directory location you configured by running the following:

```
~/myproject/manage.py collectstatic
```

The static files will then be placed in a directory called static within your project directory.

If you followed the initial server setup guide, you should have a UFW firewall protecting your server. In order to test the development server, you’ll have to allow access to the port you’ll be using. In this case, create an exception for port 8000:

```
sudo ufw allow 8000
```

Finally, test your project by starting up the Django development server with the following command:

```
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