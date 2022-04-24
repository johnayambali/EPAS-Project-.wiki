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
## Views
## Models
## Tests
## URLs
## Templates

## Migrations
See Database section of this wiki

## manage.py
See installation section of this wiki