Welcome to the Django Part 2

This course will cover a more in-depth look into Django and Software Development. We will be creating a shop where we have customers, products and orders. The full code for the various sections can be found here: https://github.com/kode2go/django-part2

But let us first discuss some import aspects about Django and software development.

# What is Django

So in the first part of the Django lessons we did a crash course to help you get you started. Now let us dig a bit deeper.
Django is a high-level Python Web framework that encourages rapid development and clean pragmatic design. A Web framework is a set of components that provide a standard way to develop websites fast and easily. Django’s primary goal is to ease the creation of complex database-driven websites. Some well known sites that use Django include PBS, Instagram, Disqus, Washington Times, Bitbucket and Mozilla.

# The Django Structure 

Before the advent of MVC frameworks, web programming mixed database code with the server side code of the page. If you have programmed for some time in a language like PHP you already did this to some extent. This problem is not particular to PHP; In fact, in most server-side languages the code is shared between at least three languages, for example, Python (or PHP), SQL, HTML.

The MVC pattern was created to separate business logic from representation. MVC is the most popular architecture in use today. Many popular frameworks like Ruby on Rails, Laravel, CodeIgniter and even Django uses it. The MVC architecture divides an application into the following three layers:

    Model.
    View.
    Controller.

Let's discuss each of them separately.

Models: Models represents how data is organized in the database. In other words, in MVC pattern we use models to define our database tables as well as the relationships between them.

Views: A view is what you see when you visit a site. For example, a blog post, a contact form etc, are all examples of views. A View contains all the information that will be eventually sent to the client i.e a web browser. Generally, views are HTML documents.

Controllers: Controller controls the flow of information. When you request a page that request is passed to the controller then it uses programmed logic to decide what information is needed to pull from the database and what information should it pass to the view. The controller is the heart of the MVC architecture because it acts as a glue between models and views.

![image](https://user-images.githubusercontent.com/29664888/157619445-bdbc05aa-61c0-4169-9612-0fa3853559ae.png)


Here is a rundown of steps involved in an MVC blog application.

    Web browser or client sends the request to the web server, asking the server to display a blog post.

    The request received by the server is passed to the controller of the application.

    The controller asks the model to fetch the blog post.

    The model sends the blog post to the controller.

    The controller then passes the blog post data to the view.

    The view uses blog post data to create an HTML page.

    At last, the controller returns the HTML content to the client.

The MVC pattern not only helps us to create and maintain a complex application. It really shines when it comes to separation of concerns. For example, In a web development company, there are web designers and there are developers. The job of web designers is to create views. The developers take these views and incorporate them with models and controllers.

## The Django Way - MTV

Django follows MVC pattern very closely but it uses slightly different terminology. Django is essentially an MTV (Model-Template-View) framework. Django uses the term Templates for Views and Views for Controller. In other words, in Django views are called templates and controllers are called views. Hence our HTML code will be in templates and Python code will be in views and models.

# High-Level View of Django:

![image](https://user-images.githubusercontent.com/29664888/157619942-7f468c7d-f46f-4d89-a45b-b88a57e879b1.png)

So the above picture shows you typical flow of a Django site chain of events.
For example, in your browser you enter the following `editusername.com` link which directs you to a website that is run using Django. When someone goes to the site, Django will recognize someone has gone to `editusername.com`, but Django needs to know what to do when someone goes to this site. So it first checks if this url is in the `urls.py` file, which it is. Then Django knows that all links or urls must be associated to a function in the `views.py` file. So Django finds out that it is associated to function called `func editusername(newname)`. Now Django knows that the function must do something so it can return an html page with content. So what does the function do? Well:

```
func editusername(newname):
 currentname = newname
 currentname -> model.py (currentname) -> sql database -> edit/update the name
 currentname -> html 

```

So the function gets the newname and puts in the currentname variable, it then goes to the `model.py` file and updates the currentname in the database. It then creates an html showing what the newname is.

Below are two more examples of the Django flow of code:

![image](https://user-images.githubusercontent.com/29664888/157620193-ac3d7bd7-bb70-403b-8f55-1846fc053e3f.png)

![image](https://user-images.githubusercontent.com/29664888/157620550-566ebf68-1d39-4f6c-a39c-37b10d003931.png)

# Front-end vs Back-end

The frontend is the part of the website users can see and interact with such as the graphical user interface (GUI) and the command line including the design, navigating menus, texts, images, videos, etc. Backend, on the contrary, is the part of the website users cannot see and interact with. Here are few example in the image below:

![image](https://user-images.githubusercontent.com/29664888/157620646-f0a4b739-d1d2-435f-acbf-a471f1c27b92.png)

# Fullstack Web Development

A Full Stack Developer is someone who works with the Back End — or server side — of the application as well as the Front End, or client side. Full Stack Developers have to have some skills in a wide variety of coding niches, from databases to graphic design and UI/UX management in order to do their job well. Here is an example:

![image](https://user-images.githubusercontent.com/29664888/157620697-49c1e9a5-4ed1-40a9-9a5f-e34bcbcbdf29.png)

# Webstack

A Web stack is the collection of software required for Web development. At a minimum, a Web stack contains an operating system (OS), a programming language, database software and a Web server. LAMP is one commonly used Web stack. Here are a few examples:

![image](https://user-images.githubusercontent.com/29664888/157620730-bb74edb3-614b-44a7-b9a9-8ca701f72e18.png)


***

**Note, we are not covering HTML in this course so refer to these notes to give you an introduction into HTML: https://www.w3schools.com/html/ it should take about 2 hours or less to go through to understand the fundamentals. Just do the section on `HTML Tutorial`. **

# Course Overview

This is a hands on course where you will need to follow the lessons and try the code yourself. Practically you will be working with two programs, your code editor and your console to run your server. This course uses `Spyder` as the code editor and the Windows command line as the console. You will be moving between these two programs all the time. We use `Spyder` as it has a well defined file structure as you will be jumping between different files all the time.

Great let us begin with the first lesson:
[Lesson 2.1](https://github.com/kode2go/django-part2/wiki/Lesson-2.1---Environment-Setup)