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

### Side Note

Note if you are already running `Nginx`, check for running:

```
systemctl status nginx
```

Then stop it:

```
sudo systemctl stop nginx
```

And then add to allowed hosts

```
ALLOWED_HOSTS = ['localhost','127.0.0.1','0.0.0.0']
```

And then you run the server with

```
python manage.py
```

Or

```
python manage.py 0.0.0.0:8000
```

But in your browser it can only be: `0.0.0.0:8000`

![image](https://user-images.githubusercontent.com/29664888/158511856-88bdcd76-352d-4546-86a9-6ebeb8fee09b.png)

### Testing Gunicorn’s Ability to Serve the Project

Before leaving your virtual environment, test Gunicorn to make sure that it can serve the application. Gunicorn replaces WSGI. Now first move into your project directory:

```
cd ~/myproject
```

Then run gunicorn to load the project’s WSGI module:

```
gunicorn --bind 0.0.0.0:8000 myproject.wsgi
```

This will start Gunicorn on the same interface that the Django development server was running on. You can go back and test the application again.

Note: The administrative interface will not have any of the styling applied since Gunicorn does not know how to find the static CSS content responsible for this.

To recap, you passed Gunicorn a module by specifying the relative directory path to Django’s wsgi.py file, which is the entry point to your application, using Python’s module syntax. Gunicorn serves as an interface to your application, translating client requests from HTTP to Python calls that your application can process. Inside of this file, a function called application was defined, which is used to communicate with the application. If you’re interested, you can learn more about the WSGI specification.

When you are finished testing, press CTRL + C in the terminal window to stop Gunicorn.

Now stop the virtual environment as well with:

```
deactivate
```

## Create a Gunicorn systemd Service File

Now that you’ve tested that Gunicorn can interact with your Django application, you should implement a more robust way of starting and stopping the application server. To accomplish this, you’ll create systemd service and socket files.

The Gunicorn socket will be created at boot and will listen for connections. When a connection occurs, systemd will automatically start the Gunicorn process to handle the connection.

Start by creating and opening a systemd socket file for Gunicorn with sudo privileges in your preferred text editor:

```
sudo nano /etc/systemd/system/gunicorn.service
```

Inside, create a [Unit] section to describe the socket, a [Socket] section to define the socket location, and an [Install] section to make sure the socket is created at the right time.

```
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

Save and close the file when you are finished.

Next, create and open a systemd service file for Gunicorn with sudo privileges in your preferred text editor. The service filename should match the socket filename with the exception of the extension:

```
sudo nano /etc/systemd/system/gunicorn.service
```

Start with the [Unit] section, which is used to specify metadata and dependencies. Add a description of your service here and tell the init system to only start this service after the networking target has been reached. Because your service relies on the socket from the socket file, you need to include a Requires directive to indicate that relationship.

Next, add a [Service] section and specify the user and group that you want the process to run under. Provide your regular user account ownership of the process since it owns all of the relevant files. Then give group ownership to the www-data group so that Nginx can communicate with Gunicorn.

Afterward, map out the working directory and specify the command to run to start the service. In this case, specify the full path to the Gunicorn executable, which is installed within your virtual environment. Then bind the process to the Unix socket you created within the /run directory so that the process can communicate with Nginx. Log all data to standard output so that the journald process can collect the Gunicorn logs. You can also specify any optional Gunicorn tweaks here. For our example, we specified 3 worker processes.

Finally, add an [Install] section. This will tell systemd what to link this service to if you enable it to start at boot. You want this service to start when the regular multi-user system is up and running:

```
[Unit]
Description=gunicorn daemon
Requires=gunicorn.socket
After=network.target

[Service]
User=sammy
Group=www-data
WorkingDirectory=/home/sammy/myprojectdir
ExecStart=/home/sammy/myprojectdir/myprojectenv/bin/gunicorn \
          --access-logfile - \
          --workers 3 \
          --bind unix:/run/gunicorn.sock \
          myproject.wsgi:application

[Install]
WantedBy=multi-user.target
```

With that, your systemd service file is complete. Save and close the file now.

Next, start the Gunicorn socket. This will create the socket file at /run/gunicorn.sock now and at boot:

```
sudo systemctl start gunicorn
```
Then enable it so that when a connection is made to that socket, systemd will automatically start the gunicorn.service to handle it:

```
sudo systemctl enable gunicorn
```

You can confirm that the operation was successful by checking for the socket file, see the next section.

## Check for the Gunicorn Socket File

Check the status of the process to find out whether it was able to start:

```
sudo systemctl status gunicorn.socket
```

Next, check for the existence of the gunicorn.sock file within the /run directory:

```
file /run/gunicorn.sock
```

If the systemctl status command indicates that an error occurred or if you do not find the gunicorn.sock file in the directory, it’s an indication that the Gunicorn socket was not created correctly. Check the Gunicorn socket’s logs by running the following:

```
sudo journalctl -u gunicorn.socket
```

Check your /etc/systemd/system/gunicorn.socket file to fix any problems before continuing.

## Testing Socket Activation

If you only started the gunicorn.socket unit, the gunicorn.service will not be active yet since the socket has not received any connections. Check the status:

```
sudo systemctl status gunicorn
```

To test the socket activation mechanism, send a connection to the socket through curl:

```
curl --unix-socket /run/gunicorn.sock localhost
```

You should receive the HTML output from your application in the terminal. This confirms that Gunicorn was started and able to serve your Django application. You can verify that the Gunicorn service is running by checking the status again:

```
You should receive the HTML output from your application in the terminal. This confirms that Gunicorn was started and able to serve your Django application. You can verify that the Gunicorn service is running by checking the status again.
```

If the output from curl or the output of systemctl status indicates that a problem occurred, check the logs for additional details:

```
sudo journalctl -u gunicorn

```

Check your /etc/systemd/system/gunicorn.service file for problems. If you make changes to the /etc/systemd/system/gunicorn.service file, reload the daemon to reread the service definition:

```
sudo systemctl daemon-reload

```

Then restart the Gunicorn process:

```
sudo systemctl restart gunicorn

```

If any issues such as these occur, troubleshoot them before continuing.

## Configure Nginx to Proxy Pass to Gunicorn

Now that Gunicorn is set up, next you’ll configure Nginx to pass traffic to the process.

Start by creating and opening a new server block in Nginx’s sites-available directory:

```
sudo nano /etc/nginx/sites-available/myproject

```

Inside, open up a new server block. Start by specifying that this block should listen on the normal port 80 and that it should respond to your server’s domain name or IP address.

Next, instruct Nginx to ignore any problems with finding a favicon. Also, tell it where to find the static assets that you collected in your ~/myprojectdir/static directory. All of these files have a standard URI prefix of /static, so you can create a location block to match those requests.

Finally, create a location / {} block to match all other requests. Inside of this location, include the standard proxy_params file from the Nginx installation and then pass the traffic directly to the Gunicorn socket:

```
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

Save and close the file when you are finished. Now, you can enable the file by linking it to the sites-enabled directory:

```
sudo ln -s /etc/nginx/sites-available/myproject /etc/nginx/sites-enabled
```

Test your Nginx configuration for syntax errors:

```
sudo nginx -t
```

If no errors are reported, go ahead and restart Nginx:

```
sudo systemctl restart nginx
```

Since you no longer need access to the development server, adjust your firewall settings by removing the rule to open port 8000:

* Note we are still using port 8000 on the development server so DO not do this, unless you are in a live production environment:

```
sudo ufw delete allow 8000
```


Then allow normal traffic on ports 80 and 443 — thereby allowing HTTP and HTTPS connections, respectively — with the following command:

```
sudo ufw allow 'Nginx Full'

```

You should now be able to go to your server’s domain or IP address to view your application. Go to `0.0.0.0:8000` in your browser:

![image](https://user-images.githubusercontent.com/29664888/158517822-676231c3-b1d0-484e-afa9-a957063665e2.png)


## Deployment Tips

https://django.readthedocs.io/en/stable/howto/deployment/checklist.html

https://www.webforefront.com/django/configuredjangosettings.html

https://www.tek-tools.com/cloud/best-practices-and-tips-for-django-logging



https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-18-04