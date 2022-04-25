# Overview of Repository

## Table of Contents

* [Overall Overview](#project-structure)
* [Forms Overview](#forms)
* [Views Overview](#views)
* [Models Overview](#models)
* [URLs Overview](#urls)
* [Templates Overview](#templates)
* [Tests Overview](#tests)
* [Migrations Overview](#migrations)
* [manage.py Overview](#managepy)

## Project Structure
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

This views file contains a 21 view functions that are listed below.

[home](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/views.py#L16)

This view is used to display all of the currently available projects that have not been assigned to a student yet. This view makes it so that the projects rendered (for all users other than students) will only be those where the project has not yet been assigned to a student, and is therefore available to apply to. This view also makes it so that the projects rendered (for students) will display projects that they have already applied to differently than those they have not yet applied to. It then renders this information and displays it using th HTML found in projectListing/home.html.

[homeDirector](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/views.py#L55)

This view is used to display all of the projects that have been matched to a student but are waiting the approval of a Program Director. This view makes it so that the applications rendered will only be those where the professor has approved the student and the student has accepted the offer. It also makes sure that any project matching that has already been approved does not show up again. It then renders this information and displays it using th HTML found in projectListing/home_director.html.

[profile](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/views.py#L64)

Old view originally used for the profile. New one can be found in users/views.py.

[myprojects](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/views.py#L67)

This view is used to display the list of projects assigned to a student. So the student logged in should see all of the projects they are associated with. This view makes it so that the projects rendered will only be those associated with the student logged in, and only show projects that have not yet been completed. It then renders this information and displays it using th HTML found in projectListing/myprojects.html.

[applications](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/views.py#L75)

This view is used to display the list of all applications a student has. So the student logged in should see all their applications. This view makes it so that the applications rendered will only be those associated with the student logged in, and will also only display applications for projects that are not already assigned to a student. It then renders this information and displays it using th HTML found in projectListing/applications.html.

[profmyactiveprojects](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/views.py#L84)

This view is used to display the list of current projects for a given professor. So the professor logged in should see all of their projects. This view makes it so that the applications rendered will only be those associated with the professor logged in. It then renders this information and displays it using th HTML found in projectListing/prof_myactiveprojects.html.

[profprojectapplications](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/views.py#L92)

This view is used to display the list of current student applications for a professors project. So the professor logged in should see all the applications. This view makes it so that the applications rendered will only be those associated with the professor logged in, and will also only display applications for projects that are not already assigned to a student. It then renders this information and displays it using th HTML found in projectListing/prof_projectapplications.html.

[PostListView](https://github.com/johnayambali/EPAS-Project-/blob/40e2506cc19ad88aaea1beead9e433aeb167631b/epas/projectListing/views.py#L129)

This view is used to display a list of projects. This view currently sorts the projects based on date.

[PostDetailView](https://github.com/johnayambali/EPAS-Project-/blob/40e2506cc19ad88aaea1beead9e433aeb167631b/epas/projectListing/views.py#L135)

This view is used to display all the attributes of the post model.

[PostCreateView](https://github.com/johnayambali/EPAS-Project-/blob/40e2506cc19ad88aaea1beead9e433aeb167631b/epas/projectListing/views.py#L139)

This view is used to allow students to create their projects. The professor will be brought to an CreateView template and will be able to enter the information needed for their project. The view also automatically assigns the professor attribute of the application to the User that made the request.

[PostUpdateView](https://github.com/johnayambali/EPAS-Project-/blob/40e2506cc19ad88aaea1beead9e433aeb167631b/epas/projectListing/views.py#L149)

This view is used to allow professors to update their projects. The professor will be brought to an UpdateView template and will be able to modify certain fields of their current projects. The view also tests that the user requesting to update the project is the same user associated with the application. This view also allows program directors to make updates to any project.

[PostUpdateView2](https://github.com/johnayambali/EPAS-Project-/blob/40e2506cc19ad88aaea1beead9e433aeb167631b/epas/projectListing/views.py#L166)

This view is used to allow program directors to approve a project once a student has been matched to it. The program director will be brought to an UpdateView template and will be able to modify the isApproved field of the post model. The view will then also assign the student who applied to the project.

[PostUpdateView3](https://github.com/johnayambali/EPAS-Project-/blob/40e2506cc19ad88aaea1beead9e433aeb167631b/epas/projectListing/views.py#L187)

This view is used to allow professors to mark their projects as complete. The professor will be brought to an UpdateView template and will be able to modify the completed field of the post model. The view also tests that the user requesting to update the project is the same user associated with the application.

[PostDeleteView](https://github.com/johnayambali/EPAS-Project-/blob/40e2506cc19ad88aaea1beead9e433aeb167631b/epas/projectListing/views.py#L202)

This view is used to allow students to delete a project. The professor will be brought to a DeleteView template and will be asked to confirm deletion. The view also tests that the user requesting to delete the project is the same user associated with the project.

[ApplicationListView](https://github.com/johnayambali/EPAS-Project-/blob/40e2506cc19ad88aaea1beead9e433aeb167631b/epas/projectListing/views.py#L213)

This view is used to display a list of applications. This view currently sorts the applications based on date.

[ApplicationDetailView](https://github.com/johnayambali/EPAS-Project-/blob/40e2506cc19ad88aaea1beead9e433aeb167631b/epas/projectListing/views.py#L219)

This view is used to display all the attributes of the application model.

[ApplicationCreateView](https://github.com/johnayambali/EPAS-Project-/blob/40e2506cc19ad88aaea1beead9e433aeb167631b/epas/projectListing/views.py#L223)

This view is used to allow students to create their applications. The student will be brought to an CreateView template and will be able to enter the information needed for their application. The view also automatically assigns the student attribute of the application to the User that made the request, and also automatically assigns the project attribute that the student is applying to.

[ApplicationUpdateView](https://github.com/johnayambali/EPAS-Project-/blob/40e2506cc19ad88aaea1beead9e433aeb167631b/epas/projectListing/views.py#L233)

This view is used to allow students to update their applications. The student will be brought to an UpdateView template and will be able to modify their current application. The view also tests that the user requesting to update the application is the same user associated with the application.

[ApplicationDeleteView](https://github.com/johnayambali/EPAS-Project-/blob/af3bdb97356923846de2250bcf502b31c659daa4/epas/projectListing/views.py#L247)

This view is used to allow students to delete an application. The student will be brought to a DeleteView template and will be asked to confirm deletion. The view also tests that the user requesting to delete the application is the same user associated with the application.

[UpdateStatusView](https://github.com/johnayambali/EPAS-Project-/blob/af3bdb97356923846de2250bcf502b31c659daa4/epas/projectListing/views.py#L272)

This view is used to allow professors to either approve or disapprove a project application. The professor is shown the Application form with just the applicationStatus field to fill in. The view also tests that the form is valid and that the user performing this action has the user type Professor.

[UpdateOfferView](https://github.com/johnayambali/EPAS-Project-/blob/af3bdb97356923846de2250bcf502b31c659daa4/epas/projectListing/views.py#L286)

This view is used to allow students to either accept or decline an offer for their project application. The student is shown the Application form with just the offerStatus field to fill in. The view also tests that the form is valid and that the user performing this action has the user type Student.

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

A Django model is the single, definitive source of information about your data. It contains the essential fields and behaviors of the data you’re storing. It is similar to tables in databases stored in sql. You define the table and the attributes associated with in. For more information of Django models, click [here](https://docs.djangoproject.com/en/4.0/topics/db/models/).

### Models File Location

    └── epas                               
        ├── epas
        ├── locale         
        ├── projectListing
        │   ├── ...
        │   ├── models.py                           <- Models for project listing pages
        │   └── ...
        │
        ├── users    
        ├── db.sqlite3                             
        └── manage.py                              

There is currently a single models.py file being used and it is located in the projectListing folder.

***

[**projectListing/models.py**](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/models.py)

This file contains 4 base models which are listed below.

[User](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/models.py#L9)

A model used for all users of the system. Subclasses of user have also been created including Student, Professor, and Program Director. 
The attributes are based on the AbstractUser type in Django.

[Post](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/models.py#L111)

A model used to represent the project instance. The current attributes are as follow:
* title -> Title of project
* description -> Description of project
* date_posted -> Date that projected was created
* professor           -> The professor who created the project. Associated with user model instance.
* student             -> The student assigned to project. Associated with user model instance. Initially null until student it selected
* desiredNumStudents  -> Number of students for project
* maxNumStudents      -> Most students able to work on project
* minTermLength       -> The minumum number of months the project can be worked on
* maxTermLength       -> The max number of months the project can be worked on
* relatedProgram      -> The program the project is associated with. Can be multiple
* course              -> The course the project is associated with. Can be multiple
* active              -> Whether or not the project is active
* isApproved          -> Whether or not the project match has been approved by the program director
* completed           -> Whether or not the project is completed

[Application](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/models.py#L142)

A model used to represent the student application instance. The current attributes are as follow:
* student            -> The student associated with the application. Associated with user model instance.
* project            -> The project associated with the application. Associated with post model instance.
* appDetails         -> Text area for students to add application details, such as why they should be chosen for the project
* applicationStatus  -> Whether the application is pending, approved, or was declined
* offerStatus        -> Whether the student has ultimately accepted the offer (pending, approved, or declined)
* isApproved         -> Whether or not the project match has been approved by the program director

[MyDocuments](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/models.py#L183)

A model used to represent the documents a student can upload. The current attributes are as follow:
* student         -> Student that the documents are associated with. Associated with user model instance.
* resumeFile      -> File for student's resume
* transcriptFile  -> File for student's transcript
* linkedinURl     -> Text field for student's LinkedIn account


***
## URLs

Django uses urls.py files to store url definitions.

### URLs File Location
    └── epas                               
        ├── epas
        │   ├── ...
        │   ├── urls.py                             <- URLs for user functions
        │   └── views.py  
        │       
        ├── locale                                  
        ├── projectListing
        │   ├── ...
        │   ├── urls.py                             <- URLs for project listing pages
        │   └── views.py                            
        │
        ├── users    
        ├── db.sqlite3                               
        └── manage.py                               

There are currently 2 urls.py files being used and they are located in the projectListing folder and the epas folder.

***
[**projectListing/urls.py**](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/urls.py)

This file contains 19 different url definitions which are listed below.

[projectListing-home](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/urls.py#L9)

This url definition defines the url for displaying the home page, or the view projects page. It is rendered using the view home and has the path ''.

[projectListing-profile](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/urls.py#L10)

This url definition defines the url for displaying the profile page of the user. It is rendered using the view profile and has the path 'profile/'.

[projectListing-homeDirector](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/urls.py#L11)

This url definition defines the url for displaying the home page of the program director. It is rendered using the view homeDirector and has the path 'approval/'.

[projectListing-myprojects](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/urls.py#L12)

This url definition defines the url for displaying the my projects page for students. It is rendered using the view myprojects and has the path 'myprojects/'.

[projectListing-applications](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/urls.py#L13)

This url definition defines the url for displaying the my applications page for students. It is rendered using the view applications and has the path 'applications/'.

[post-create](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/urls.py#L14)

This url definition defines the url for displaying the add project page. It is rendered using the view PostCreateView and has the path 'post/new/'.

[post-detail](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/urls.py#L15)

This url definition defines the url for displaying the project information. It is rendered using the view PostDetailView and has the path 'post/<int:pk>/'. It also uses the primary key of the post instance in the url.

[post-update](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/urls.py#L16)

This url definition defines the url for displaying the page to update a project. It is rendered using the view PostUpdateView and has the path 'post/<int:pk>/update'. It also uses the primary key of the post instance in the url.

[post-assign](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/urls.py#L17)

This url definition defines the url for displaying the page for a project director to approve a project and student match. It is rendered using the view PostUpdateView2 and has the path 'post/<int:pk>/assign'. It also uses the primary key of the post instance in the url.

[post-complete](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/urls.py#L18)

This url definition defines the url for displaying the page for a professor to mark their project as complete. It is rendered using the view PostUpdateView3 and has the path 'post/<int:pk>/complete'. It also uses the primary key of the post instance in the url.

[post-delete](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/urls.py#L19)

This url definition defines the url for displaying the page for a professor to delete their project. It is rendered using the view PostDeleteView and has the path 'post/<int:pk>/delete'. It also uses the primary key of the post instance in the url.

[application-create](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/urls.py#L20)

This url definition defines the url for displaying the page for students to create an application to a project. It is rendered using the view ApplicationCreateView and has the path 'post/<int:pk>/apply'. It also uses the primary key of the post instance in the url.

[application-detail](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/urls.py#L21)

This url definition defines the url for displaying the details of an application. It is rendered using the view ApplicationDetailView and has the path 'application/<int:pk>/'. It also uses the primary key of the application.project instance in the url.

[application-update](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/urls.py#L22)

This url definition defines the url for displaying the page for a students to update their application. It is rendered using the view ApplicationUpdateView and has the path 'application/<int:pk>/update'. It also uses the primary key of the application.project instance in the url.

[application-status](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/urls.py#L23)

This url definition defines the url for displaying the page for a professors to make a decision on an application. It is rendered using the view UpdateStatusView and has the path 'application/<int:pk>/status'. It also uses the primary key of the application.project instance in the url.

[application-offer](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/urls.py#L24)

This url definition defines the url for displaying the page for a students to make a decision on a project offer. It is rendered using the view UpdateOfferView and has the path 'application/<int:pk>/offer'. It also uses the primary key of the application.project instance in the url.

[application-delete](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/urls.py#L25)

This url definition defines the url for displaying the page for a students to delete their application. It is rendered using the view ApplicationDeleteView and has the path 'application/<int:pk>/delete'. It also uses the primary key of the application.project instance in the url.

[projectListing-prof_projectapplication](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/urls.py#L26)

This url definition defines the url for displaying the page containing all the applications for a professors projects. It is rendered using the view profprojectapplications and has the path 'profprojectapplications/'.

[projectListing-prof_myactiveprojects](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/urls.py#L27)

This url definition defines the url for displaying the page for professors current projects. It is rendered using the view profmyactiveprojects and has the path 'profactiveprojects/'.

***
[**users/urls.py**](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/epas/urls.py)

This file contains 6 different url definitions which are listed below.

[admin](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/epas/urls.py#L11)

This url definition defines the url for displaying the admin view of the EPAS. It is rendered using admin.site.urls and has the path 'admin/'.

[register](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/epas/urls.py#L12)

This url definition defines the url for displaying the user registration page. It is rendered using the view registration_view and has the path 'register/'.

[profile](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/epas/urls.py#L13)

This url definition defines the url for displaying the user profile pages. It is rendered using the view profile and has the path 'profile/'.

[login](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/epas/urls.py#L14)

This url definition defines the url for displaying the login page. It is rendered using the view LoginView and has the path 'login/'.

[logout](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/epas/urls.py#L15)

This url definition defines the url for displaying the page logout page. It is rendered using the view LogoutView and has the path 'logout/'.

[include('projectListing.urls')](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/epas/urls.py#L16)

This url definition states to include the urls definied in projectListing/urls.py.

***

## Templates
See [front end](https://github.com/johnayambali/EPAS-Project-/wiki/Frontend) section of this wiki for more information on what templates in Django are.

### Templates File Locations
    └── epas                               
        ├── epas    
        ├── locale                                    
        ├── projectListing
        │   ├── ...
        │   ├── templates                           <- Folder containing templates for project listing pages
        │   └── ...
        │
        ├── users    
        │   ├── migrations                         
        │   ├── templates                           <- Folder containing templates for user functions
        │   └── ...
        │
        ├── db.sqlite3                              
        └── manage.py                               

There are currently two migrations folders in EPAS. One is located in the projectListing folder and the other is located in the users folder.

***
[**projectListing/templates**](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/templates/projectListing/)

This folder contains 13 templates which are listed below.

[application_confirm_delete.html](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/templates/projectListing/application_confirm_delete.html)

This template is used to store the HTML code for deleting an application. When a student wants to delete one of their applications, they are redirected to this page.

[application_detail.html](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/templates/projectListing/application_detail.html)

This template is used to store the HTML code for application details.

[application_form.html](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/templates/projectListing/application_form.html)

This template is used to store the HTML code for a new application page. When a student wants to apply for a project, they are redirected to this page.

[applications.html](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/templates/projectListing/applications.html)

This template is used to store the HTML code for the students applications page. When a student wants to view a list of their applications, they are redirected to this page.

[base.html](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/templates/projectListing/base.html)

This template is used to store the HTML code for the base of most pages. This html is rendered on every page on the site and contains the header.

[home.html](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/templates/projectListing/home.html)

This template is used to store the HTML code for the home page/view projects page. When any user wants to view a list of available projects, they are redirected to this page.

[home_director.html](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/templates/projectListing/home_director.html)

This template is used to store the HTML code for the home page for the program director, which contains a list of all the project matches that need their approval. When the program director wants to view a list of projects and applications awaiting their approval, they are redirected to this page.

[myprojects.html](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/templates/projectListing/myprojects.html)

This template is used to store the HTML code for the students project page. When a wants to see the projects that are assigned to them (that they are going to be working on this semester), they are redirected to this page.

[post_confirm_delete.html](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/templates/projectListing/post_confirm_delete.html)

This template is used to store the HTML code for deleting a project. When a professor wants to delete one of their projects, they are redirected to this page.

[post_detail.html](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/templates/projectListing/post_detail.html)

This template is used to store the HTML code for project details.

[post_form.html](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/templates/projectListing/post_form.html)

This template is used to store the HTML code for creating a new project. When a professor wants to add a new project, they are redirected to this page.

[prof_myactiveprojects.html](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/templates/projectListing/prof_myactiveprojects.html)

This template is used to store the HTML code for the professors projects page. When a professor wants to view all of their projects, they are redirected to this page.

[prof_projectapplications.html](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/projectListing/templates/projectListing/prof_projectapplications.html)

This template is used to store the HTML code for the professors application page. When a professor wants to view all of the applications for any of their projects, they are redirected to this page.

***
[**users/templates**](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/users/templates/projectListing/)

This folder contains 4 templates which are listed below.

[login.html](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/users/templates/users/login.html)

This template is used to store the HTML code for the login page. When users want to login, they are redirected to this page.

[logout.html](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/users/templates/users/logout.html)

This template is used to store the HTML code for the logout page. When users want to logout, they are redirected to this page.

[profile.html](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/users/templates/users/profile.html)

This template is used to store the HTML code for the profile page. When users want to view their profile, they are redirected to this page.

[register.html](https://github.com/johnayambali/EPAS-Project-/blob/6653c4e00a3737e6f4294f15dea34c1e1c25c66d/epas/users/templates/users/register.html)

This template is used to store the HTML code for the registration page. When users want to create an account, they are redirected to this page.

***


## Tests
See [testing](https://github.com/johnayambali/EPAS-Project-/wiki/Testing) section of this wiki for more information on how tests have been run on EPAS.

### Tests File Location
    └── epas                               
        ├── epas
        ├── locale                                  
        ├── projectListing
        │   ├── ...
        │   ├── tests                               <- Folder containing tests for project listing pages
        │   └── ...
        │
        ├── users    
        ├── db.sqlite3                      
        └── manage.py   

There is currently one tests folders in EPAS. It is located in the projectListing folder.                           

## Migrations
See [database](https://github.com/johnayambali/EPAS-Project-/wiki/Database) section of this wiki for more information on how migrations are done on EPAS.

### Migrations File Location

    └── epas                               
        ├── epas
        ├── locale                                 
        ├── projectListing
        │   ├── migrations                          <- Folder containing database migrations for changes to project listing model
        │   └── ...
        │
        ├── users    
        │   ├── migrations                          <- Folder containing database migrations for changes to user models
        │   └── ...
        │
        ├── db.sqlite3                           
        └── manage.py                              

There are currently two migrations folders in EPAS. One is located in the projectListing folder and the other is located in the users folder.

## manage.py
See [installation](https://github.com/johnayambali/EPAS-Project-/wiki/Installation) section of this wiki for more information on what the manage.py file does for EPAS.

### manage.py File Location

    └── epas                               
        ├── epas
        ├── locale                                      
        ├── projectListing
        ├── users    
        ├── db.sqlite3                              
        └── manage.py                               <- Configuration file for EPAS