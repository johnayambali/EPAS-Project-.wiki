# Overview of Repository

Project Structure
------------------

    └── epas                               
        ├── epas
        │   ├── __init__.py
        │   ├── asgi.py                             <- ASGI config for epas project.
        │   ├── settings.py                         <- Django settings for epas project.
        │   ├── urls.py                             <- URLs for user functions
        │   └── wsgi.py                             <- WSGI config for epas project.
        │       
        ├── locale                                  <- Folder containing translations for internationalization
        │       
        ├── projectListing
        │   ├── migrations                          <- Folder containing database migrations for changes to project listing model
        │   ├── static                              <- Folder containing CSS
        │   ├── templates                           <- Folder containing templates for project listing pages
        │   ├── tests                               <- Folder containing tests for project listing pages
        │   ├── __init__.py                         
        │   ├── admin.py                            <- Admin configuration file
        │   ├── apps.py                             <- App configuration file
        │   ├── forms.py                            <- Forms for project listing pages
        │   ├── models.py                           <- Models for project listing pages
        │   ├── urls.py                             <- URLs for project listing pages
        │   └── views.py                            <- Views for project listing pages
        │
        ├── users    
        │   ├── migrations                          <- Folder containing database migrations for changes to user models
        │   ├── templates                           <- Folder containing templates for user functions
        │   ├── __init__.py                         
        │   ├── admin.py                            <- Empty admin configuration file
        │   ├── apps.py                             <- App configuration file
        │   ├── forms.py                            <- File containing registration form
        │   ├── models.py                           <- Empty file that can house future models
        │   ├── tests.py                            <- Empty file for possible django tests
        │   └── views.py                            <- File containing registration view
        │
        ├── db.sqlite3                              <- Database for EPAS
        └── manage.py                               <- Configuration file for EPAS


------------------

## Forms
See [back end](https://github.com/johnayambali/EPAS-Project-/wiki/Backend) section of this wiki for more information on what forms in Django are.

Forms are a class in Django that can be utilized to create easy templates for forms for your system. It allows you to get input from your user in an easy way. For more information on what forms in Django are and how to use them click [here](https://docs.djangoproject.com/en/4.0/topics/forms/).

### Forms File Locations

    └── epas                               
        ├── epas
        ├── locale                                    
        ├── projectListing
        │   ├── ...                       
        │   ├── forms.py                            <- Forms for project listing pages
        │   └── ...
        │
        ├── users    
        │   ├── ...
        │   ├── forms.py                            <- File containing registration form
        │   └── ...
        │
        ├── db.sqlite3                              
        └── manage.py                               

There are currently two forms.py files in EPAS. One is located in the projectListing folder and the other is located in the users folder.

***
[**projectListing/forms.py**](https://github.com/johnayambali/EPAS-Project-/blob/af3bdb97356923846de2250bcf502b31c659daa4/epas/projectListing/forms.py)

This forms file contains the form used for adding a project. When a professor needs to add a project, this form specifies what fields will need to be filled out by the professor to be used to create a project instance.
***
[**users/forms.py**](https://github.com/johnayambali/EPAS-Project-/blob/af3bdb97356923846de2250bcf502b31c659daa4/epas/users/forms.py)

This forms file contains the form used for registering a user. When a user registers there account, they need to input some information. This form indicates what fields the user needs to provide in order to create a new user instance.
***
## Views
A view function in Django is a Python function that takes a web request and returns a web response. The view itself contains whatever arbitrary logic is necessary to return that response. Views are used to help define what should be loaded onto a page, or what format this information should be displayed, or even what page itself should be loaded. These views are then used when defining URL paths, which will be seen further down in this part of the wiki. For more information on what views in Django are and how to use them click [here](https://docs.djangoproject.com/en/4.0/topics/http/views/).

### Views File Locations
    └── epas                               
        ├── epas      
        ├── locale
        ├── projectListing
        │   ├── ...
        │   └── views.py                            <- Views for project listing pages
        │
        ├── users    
        │   ├── ...
        │   └── views.py                            <- File containing registration view
        │
        ├── db.sqlite3                              
        └── manage.py                               

There are currently two views.py files in EPAS. One is located in the projectListing folder and the other is located in the users folder.

***

[**projectListing/views.py**](https://github.com/johnayambali/EPAS-Project-/blob/af3bdb97356923846de2250bcf502b31c659daa4/epas/projectListing/views.py)

This views file contains a 22 view functions that are listed below.

[]()
[]()
[]()
[]()
[]()
[]()
[]()

***

[**users/views.py**](https://github.com/johnayambali/EPAS-Project-/blob/af3bdb97356923846de2250bcf502b31c659daa4/epas/users/views.py)

This views file contains a 2 view functions that are listed below.

[registration_view](https://github.com/johnayambali/EPAS-Project-/blob/af3bdb97356923846de2250bcf502b31c659daa4/epas/users/views.py#L11) 

This view renders the users profile using the HTML code found in users/register.html. This view is also used to check whether the registration form is valid or not. If valid, then the user is redirected to the login page. Otherwise, the user must fill in the form again. 

[profile](https://github.com/johnayambali/EPAS-Project-/blob/af3bdb97356923846de2250bcf502b31c659daa4/epas/users/views.py#L32)

This view renders the users profile using the HTML code found in users/profile.html.

***

## Models
See [database](https://github.com/johnayambali/EPAS-Project-/wiki/Database) section of this wiki for more information on what models in Django are.

## URLs

## Templates
See [front end](https://github.com/johnayambali/EPAS-Project-/wiki/Frontend) section of this wiki for more information on what templates in Django are.

## Tests
See [testing](https://github.com/johnayambali/EPAS-Project-/wiki/Testing) section of this wiki for more information on how tests have been run on EPAS.

## Migrations
See [database](https://github.com/johnayambali/EPAS-Project-/wiki/Database) section of this wiki for more information on how migrations are done on EPAS.

## manage.py
See [installation](https://github.com/johnayambali/EPAS-Project-/wiki/Installation) section of this wiki for more information on what the manage.py file does for EPAS.