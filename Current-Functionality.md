# Current Functionality

## Table of Contents

* [All Users](#all-users)
* [Professors](#professor)
* [Students](#student)
* [Program Directors](#program-director)
* [Logic](#logic)
* [Internationalizaion](#internationalization)

## All Users
### Register

Currently, the EPAS allows users to create an account and register for the EPAS. This is how accounts are created for EPAS at the moment, and may be changed. When a user is not logged in, they will see a sign up button in the navigation bar. By clicking on this, they will be redirected to a registration page where they will be asked to sign up and fill in some mandatory fields. If all of the fields are valid, the user will have successfully created their account.

This function is visualized below.

![Registration1](https://github.com/johnayambali/EPAS-Project-/blob/4c75f4e3f564abaa14d422e30329573ba60bed63/epas/epas/WikiScreenShots/AllUsers/Registration/Registration1.png)
![Registration1](https://github.com/johnayambali/EPAS-Project-/blob/4c75f4e3f564abaa14d422e30329573ba60bed63/epas/epas/WikiScreenShots/AllUsers/Registration/Registration2.png)

Current Code for Registration:
* Code for registration _form_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/users/forms.py#L5).

* Code for registration _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/users/templates/users/register.html).

* Code for registration _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/users/views.py#L11).

* Code for registration _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/epas/urls.py#L12).

***

### Login/Logout

The EPAS allows users to login and logout of their account. 

When a user is logged out, they are able to see a login button in the navigation bar. When this button is clicked they are redirected to the login page, which is visualised below. If their credentials are correct, then they will be logged in to their account.

![Login](https://github.com/johnayambali/EPAS-Project-/blob/4c75f4e3f564abaa14d422e30329573ba60bed63/epas/epas/WikiScreenShots/AllUsers/Login_Logout/Login.png)

When a user is logged in, they are able to see a logout button in the navigation bar. When this button is clicked, they will be redirected to a logout page, as shown below.

![Logout](https://github.com/johnayambali/EPAS-Project-/blob/4c75f4e3f564abaa14d422e30329573ba60bed63/epas/epas/WikiScreenShots/AllUsers/Login_Logout/Logout.png)

Current Code for Login/Logout:

* Code for login _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/users/templates/users/login.html).

* Code for logout _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/users/templates/users/logout.html).

* Code for login _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/epas/urls.py#L14).

* Code for logout _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/epas/urls.py#L15).

***

### View currently available projects

There is a page that allows users to view a list of all available projects. This page displays the project title, decription, and a few other important attributes about the project. All users will see a view project button that can be clicked on to see more information about the project. If a student is logged in and has already applied for the project, they will see a view application button. If a professor is logged in, they will see an edit project button below projects that are their own.

This page is visualized below.

![Logout](https://github.com/johnayambali/EPAS-Project-/blob/4c75f4e3f564abaa14d422e30329573ba60bed63/epas/epas/WikiScreenShots/AllUsers/ViewProjects/ViewProjects.png)

Current Code for Find Projects:
* Code for home _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/home.html).

* Code for home _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L16).

* Code for home _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L9).

## Professor
### Post Project
Current Code for Adding Project:

* Code for adding project _form_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/forms.py#L4).

* Code for adding project _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/post_form.html).

* Code for adding project _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L139).

* Code for adding project _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L14).

***

### Update Project
Current Code for Updating Project:
* Code for updating project _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/post_form.html) (same HTML code as Adding Project).

* Code for updating project _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L149).

* Code for updating project _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L16).

***
### Delete Project
Current Code for Delete Project:
* Code for deleting project _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/post_confirm_delete.html).

* Code for deleting project _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L202).

* Code for deleting project _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L19).

***
### View Project Applications
Current Code for Viewing Project Applications:
* Code for viewing project applications _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/prof_projectapplications.html).

* Code for viewing project applications _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L92).

* Code for viewing project applications _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L27).

***
### Approve Project Applications
Current Code for Approving Project Application:
* Code for approving project application _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/application_form.html) (same HTML code as Adding Application).

* Code for approving project application _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L272).

* Code for approving project application _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L24).

***
### Mark Project as Complete
Current Code for Marking Project as Complete:
* Code for marking project as complete _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/post_form.html) (same HTML code as Adding Project).

* Code for marking project as complete _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L187).

* Code for marking project as complete _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L18).

***
### View Current Projects
Current Code for View Projects:
* Code for viewing projects _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/prof_myactiveprojects.html).

* Code for viewing projects _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L84).

* Code for viewing projects _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L28).


## Student
### Apply for project
Current Code for Apply to Projects:
* Code for applying to projects _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/application_form.html).

* Code for applying to projects _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L223).

* Code for applying to projects _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L20).

***

### Update project application
Current Code for Updating Project Application:
* Code for updating application _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/application_form.html) (Same HTML for adding application).

* Code for updating application _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L233).

* Code for updating application _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L22).

***

### Delete project application
Current Code for Deleting Project Application:
* Code for deleting application _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/application_confirm_delete.html).

* Code for deleting application _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L247).

* Code for deleting application _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L26).

***

### View all project applications
Current Code for Viewing all their Applications:
* Code for viewing all their applications _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/applications.html).

* Code for viewing all their applications _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L75).

* Code for viewing all their applications _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L13).

***

### Accept project offer
Current Code for Accepting Project Offer:
* Code for accepting project offer _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/application_form.html) (Same HTML for adding application).

* Code for accepting project offer _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L286).

* Code for accepting project offer _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L25).


***

### View current project(s) assigned to them
Current Code for Viewing Current Projects:
* Code for viewing their assigned projects _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/myprojects.html).

* Code for viewing their assigned projects _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L67).

* Code for viewing their assigned projects _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L12).

## Program Director
A program director who is also a professor also has all the same functionalities as a regular professor. Below is just what functionality they have on top of being a professor.

## View all Projects Waiting Approval
Current Code for Viewing Projects Waiting for Approval:
* Code for viewing projects waiting approval _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/home_director.html).

* Code for iewing projects waiting approval _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L55).

* Code for iewing projects waiting approval _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L11).

***

### Approve Projects
Current Code for Approving Projects:
* Code for approving projects _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/post_form.html) (same HTML code as Adding Project).

* Code for approving projects _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L166).

* Code for approving projects _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L17).

## Logic
**Authenticated users have seperate views**

Code example for this logic can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/base.html#L30).

***

**Student can only apply to the same project once**

Code example for this logic can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/models.py#L173).

***

**Once applied, button shows up as view application instead of view project**

Code example for this logic can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/home.html#L20).

***

**Professor views edit project instead of view project for their own project**

Code example for this logic can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/home.html#L48).

***

**Once Project is Assigned, applications for that project are removed (for both the student and professor)**

Code example for this logic can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L76).

***

**Once Project is Assigned, the project is no longer visible in available projects**

Code example for this logic can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/af3bdb97356923846de2250bcf502b31c659daa4/epas/projectListing/views.py#L19).

***

**Once Project is marked as completed, it is removed from Students project list**

Code example for this logic can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/af3bdb97356923846de2250bcf502b31c659daa4/epas/projectListing/views.py#L68).

## Internationalization
Django offers a convenient way to implement internationalization in a project. Using the i18n module, strings can be targeted using `trans` as such: `{% trans "Enter targeted string here" %}`

Accepted languages can be added in the [settings.py](https://github.com/johnayambali/EPAS-Project-/blob/main/epas/epas/settings.py) file. Once strings have been targeted for translation, the following commands needs to be run in a command box:
`py manage.py makemessages` This will add all of the targeted string to the [django.po](https://github.com/johnayambali/EPAS-Project-/blob/main/epas/locale/fr/LC_MESSAGES/django.po) file which can then be manually translated by the developer.
`py manage.py compilemessages` This command compiles all of the established translations.

* Code for adding/editing current languages can be found [here](https://github.com/johnayambali/EPAS-Project-/blob/main/epas/epas/settings.py#L123)

* Code for the language switching button can be found [here](https://github.com/johnayambali/EPAS-Project-/blob/main/epas/projectListing/templates/projectListing/base.html#L78)

* Code for the translation can be found [here](https://github.com/johnayambali/EPAS-Project-/blob/main/epas/locale/fr/LC_MESSAGES/django.po)

