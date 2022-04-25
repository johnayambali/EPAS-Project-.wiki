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

The EPAS allows professors to post their own projects. When the professor is logged into their account, they will view an Add Project button on the right hand side of their navigation bar. When they click on this link, they will be redirected to the Add Project page. The professor will be prompted to fill in a few fields for their project. If the form is valid, the project will be added to the system, and linked directly to the professor posting the project. The project will now be visible to all other users on the view project page.

This function can be seen below.

![Add Project1](https://github.com/johnayambali/EPAS-Project-/blob/e7d948dd2bc3e8b9d3e79ad0535e9b21b52478d2/epas/epas/WikiScreenShots/Professor/AddProject/AddProject1.png)
![Add Project2](https://github.com/johnayambali/EPAS-Project-/blob/e7d948dd2bc3e8b9d3e79ad0535e9b21b52478d2/epas/epas/WikiScreenShots/Professor/AddProject/AddProject2.png)

Current Code for Adding Project:

* Code for adding project _form_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/forms.py#L4).

* Code for adding project _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/post_form.html).

* Code for adding project _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L139).

* Code for adding project _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L14).

***

### Update Project

The EPAS allows professors to update their own projects. When the professor is logged into their account, they will be able to update their project in several ways. If they visit the Posted Project page, any project that is there's will say "Edit Project". This will redirect them to the update project page. They can also click on the My Current Project page, and this will show them all of their projects. They can click on view project to see options for their project including updating it. When they click on either of the above mentioned links, they will be redirected to a page that will display them with 2 options; Delete Project or Update Project. This page can be seen below.

![Add Project1](https://github.com/johnayambali/EPAS-Project-/blob/e7d948dd2bc3e8b9d3e79ad0535e9b21b52478d2/epas/epas/WikiScreenShots/Professor/ProjectOptions.png)

If the professor clicks on the Update Project button, they will be redirected to the update project page. The professor will be shown the form they previously filled out, with the option to modify a few fields for their project. If the form is valid, the project will be updated in the system.

This function can be seen below.

![Add Project2](https://github.com/johnayambali/EPAS-Project-/blob/e7d948dd2bc3e8b9d3e79ad0535e9b21b52478d2/epas/epas/WikiScreenShots/Professor/UpdateProject/UpdateProject1.png)
![Add Project2](https://github.com/johnayambali/EPAS-Project-/blob/e7d948dd2bc3e8b9d3e79ad0535e9b21b52478d2/epas/epas/WikiScreenShots/Professor/UpdateProject/UpdateProject2.png)

Current Code for Updating Project:
* Code for updating project _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/post_form.html) (same HTML code as Adding Project).

* Code for updating project _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L149).

* Code for updating project _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L16).

***
### Delete Project

The EPAS allows professors to delete their own projects. When the professor is logged into their account, they will be able to delete their projects in several ways. If they visit the Posted Project page, any project that is there's will say "Edit Project". This will redirect them to the delete project page. They can also click on the My Current Project page, and this will show them all of their projects. They can click on view project to see options for their project including deleting it. When they click on either of the above mentioned links, they will be redirected to a page that will display them with 2 options; Delete Project or Update Project. This page can be seen below.

![Add Project1](https://github.com/johnayambali/EPAS-Project-/blob/e7d948dd2bc3e8b9d3e79ad0535e9b21b52478d2/epas/epas/WikiScreenShots/Professor/ProjectOptions.png)

If the professor clicks on the Delete Project button, they will be redirected to the delete project page. The professor will be asked to confirm that they want to delete their project. If they click confirm, the project will be deleted from EPAS and removed from all pages and remove any applications associated to it.

This function can be seen below.

![Update Project](https://github.com/johnayambali/EPAS-Project-/blob/e7d948dd2bc3e8b9d3e79ad0535e9b21b52478d2/epas/epas/WikiScreenShots/Professor/DeleteProject/DeleteProject.png)

Current Code for Delete Project:
* Code for deleting project _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/post_confirm_delete.html).

* Code for deleting project _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L202).

* Code for deleting project _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L19).

***
### View Project Applications

The EPAS allows professors to view all of the applications for their projects in one place. When the professor is logged in, they can visit the Project Applications page to view all of the applications from students for their projects. From this page the professor can also click on each application to make a decision (either to accept or reject an application). When an application has been accepted by the professor, the student still needs to make a decision on the offer, and the professor will be able to see the offer status on this page as well. 

This function can be seen below.

![Delete Project](https://github.com/johnayambali/EPAS-Project-/blob/e7d948dd2bc3e8b9d3e79ad0535e9b21b52478d2/epas/epas/WikiScreenShots/Professor/ViewApplications/ViewApplications.png)

Current Code for Viewing Project Applications:
* Code for viewing project applications _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/prof_projectapplications.html).

* Code for viewing project applications _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L92).

* Code for viewing project applications _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L27).

***
### Approve Project Applications

The EPAS allows a professor to approve(or reject) project applications for the student they want to assign to their project. If the professor is logged in, they are able to approve(or reject) a project application by visiting the Project Applications page. From here they can click on the view application link. They will be redirected to a page to view the application. From here they are then prompted to make a decision on the application. The professor can then choose to accept or reject an application. If the application is accepted, then the student will need to accept the offer. Otherwise the application will be removed from the Project Applications page.

This function can be seen below.

![Approve Application1](https://github.com/johnayambali/EPAS-Project-/blob/e7d948dd2bc3e8b9d3e79ad0535e9b21b52478d2/epas/epas/WikiScreenShots/Professor/ApproveApplication/ApproveApplication1.png)

![Approve Application2](https://github.com/johnayambali/EPAS-Project-/blob/e7d948dd2bc3e8b9d3e79ad0535e9b21b52478d2/epas/epas/WikiScreenShots/Professor/ApproveApplication/ApproveApplication2.png)

Current Code for Approving Project Application:
* Code for approving project application _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/application_form.html) (same HTML code as Adding Application).

* Code for approving project application _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L272).

* Code for approving project application _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L24).

***
### Mark Project as Complete

The EPAS allows professors to mark their projects as complete. When a professor is logged in, they can visit the My Current Projects page. If there is a student assigned to their project, they will see an option to Mark Project as Complete. By clicking on this link, they will be brought to a page to confirm that they want to mark their project as complete. Marking the project as complete means that the project is over, and will therefore be removed from the students project page.

This function can be seen below.

![Mark Complete1](https://github.com/johnayambali/EPAS-Project-/blob/e7d948dd2bc3e8b9d3e79ad0535e9b21b52478d2/epas/epas/WikiScreenShots/Professor/MarkComplete/MarkComplete1.png)
![Mark Complete3](https://github.com/johnayambali/EPAS-Project-/blob/e7d948dd2bc3e8b9d3e79ad0535e9b21b52478d2/epas/epas/WikiScreenShots/Professor/MarkComplete/MarkComplete3.png)

Current Code for Marking Project as Complete:
* Code for marking project as complete _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/post_form.html) (same HTML code as Adding Project).

* Code for marking project as complete _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L187).

* Code for marking project as complete _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L18).

***
### View Current Projects

The EPAS allows professors to view all of their current projects on one page. If the professor is logged in they can see the My Current Project page in their navigation bar. By clicking on this, the professor will be redirected to a page that displays all of the projects they have added to the EPAS that are not completed and active. If there are no projects, then they will be prompted with a message to add a project.

This function can be seen below.


![View Projects](https://github.com/johnayambali/EPAS-Project-/blob/e7d948dd2bc3e8b9d3e79ad0535e9b21b52478d2/epas/epas/WikiScreenShots/Professor/ViewProjects/ViewProjects.png)

Current Code for View Projects:
* Code for viewing projects _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/prof_myactiveprojects.html).

* Code for viewing projects _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L84).

* Code for viewing projects _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L28).


## Student
### Apply for project

The EPAS will allow students to apply to projects. In order to apply for a project, the student must be logged in. When the student is logged in, they can go to the Posted Project page to view all projects eligible to apply to. If a student has previously applied to a project, they will not be able to apply to this project again. Any project that the student has not applied to yet will display a view project button. If the student clicks on this button they will be brought to a page to see more information about the project. This page is shown below.

![Create Application1](https://github.com/johnayambali/EPAS-Project-/blob/e7d948dd2bc3e8b9d3e79ad0535e9b21b52478d2/epas/epas/WikiScreenShots/Student/CreateApplication/Apply1.png)

If the student clicks on the apply button on the page shown above, they will be redirected to an application form. Here the student can add information for their application, and explain a bit about why they would like to work on the project. If the form is valid, then their applicaiton will be created, linked to the project and to the student themselves. This form can be seen below.

![Create Application2](https://github.com/johnayambali/EPAS-Project-/blob/e7d948dd2bc3e8b9d3e79ad0535e9b21b52478d2/epas/epas/WikiScreenShots/Student/CreateApplication/Apply2.png)

Current Code for Apply to Projects:
* Code for applying to projects _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/application_form.html).

* Code for applying to projects _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L223).

* Code for applying to projects _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L20).

***

### Update project application

The EPAS allows students to update their applications. When the student is logged into their account, they will be able to update their applications in several ways. If they visit the Posted Project page, any project that they have applied to will say "Edit Application". This will redirect them to the update project page. They can also click on the My Applications page, and this will show them all of their applications. They can click on view application to see options for their project including updating it. When they click on either of the above mentioned links, they will be redirected to a page that will display them with 2 options; Delete Application or Update Application. This page can be seen below.

![Update Application1](https://github.com/johnayambali/EPAS-Project-/blob/e7d948dd2bc3e8b9d3e79ad0535e9b21b52478d2/epas/epas/WikiScreenShots/Student/ApplicationOptions.png)

If the student clicks on the Update Application button, they will be redirected to the update application page. The student will be shown the form they previously filled out for their application, with the option to modify it. If the form is valid, the application will be updated in the system.

This function can be seen below.

![Update Application2](https://github.com/johnayambali/EPAS-Project-/blob/e7d948dd2bc3e8b9d3e79ad0535e9b21b52478d2/epas/epas/WikiScreenShots/Student/UpdateApplication/UpdateApplication%20.png)

Current Code for Updating Project Application:
* Code for updating application _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/application_form.html) (Same HTML for adding application).

* Code for updating application _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L233).

* Code for updating application _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L22).

***

### Delete project application

The EPAS allows students to delete their applications. When the student is logged into their account, they will be able to delete their applications in several ways. If they visit the Posted Project page, any project that they have applied to will say "Edit Application". This will redirect them to the delete project page. They can also click on the My Applications page, and this will show them all of their applications. They can click on view application to see options for their project including deleting it. When they click on either of the above mentioned links, they will be redirected to a page that will display them with 2 options; Delete Application or Update Application. This page can be seen below.

![Delete Application1](https://github.com/johnayambali/EPAS-Project-/blob/e7d948dd2bc3e8b9d3e79ad0535e9b21b52478d2/epas/epas/WikiScreenShots/Student/ApplicationOptions.png)

If the student clicks on the Delete Application button, they will be redirected to the delete application page. The student will be asked to confirm that they want to delete their application. If they click confirm, their application will be deleted from EPAS and removed from the professors application page.

This function can be seen below.

![Delete Application2](https://github.com/johnayambali/EPAS-Project-/blob/e7d948dd2bc3e8b9d3e79ad0535e9b21b52478d2/epas/epas/WikiScreenShots/Student/DeleteApplication/DeleteApplication.png)

Current Code for Deleting Project Application:
* Code for deleting application _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/application_confirm_delete.html).

* Code for deleting application _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L247).

* Code for deleting application _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L26).

***

### View all project applications

The EPAS allows students to view all the applications they have on one page. If the student is logged in they can see the My Applications page in their navigation bar. By clicking on this, the student will be redirected to a page that displays all of the applications they have for projects that are still available and the status of these applications. If there are no applications, then they will be prompted with a message to apply to a project.

This function can be seen below.


![View Applications](https://github.com/johnayambali/EPAS-Project-/blob/e7d948dd2bc3e8b9d3e79ad0535e9b21b52478d2/epas/epas/WikiScreenShots/Student/ViewMyApplications/ViewMyApplications.png)

Current Code for Viewing all their Applications:
* Code for viewing all their applications _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/applications.html).

* Code for viewing all their applications _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L75).

* Code for viewing all their applications _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L13).

***

### Accept project offer

The EPAS will allow students to accept a project offer. When the student is logged in, they can accept project offers by visiting the My Applications page. They can see the status of their applications on this page. Any application marked as Approved means that they have been selected for the project. They can then click on view application. This is see below.

![Accept Offer1](https://github.com/johnayambali/EPAS-Project-/blob/e7d948dd2bc3e8b9d3e79ad0535e9b21b52478d2/epas/epas/WikiScreenShots/Student/AcceptOffer/AcceptOffer1.png)

The student will then be shown the option to make a decision on their offer. This page is seen below.

![Accept Offer2](https://github.com/johnayambali/EPAS-Project-/blob/e7d948dd2bc3e8b9d3e79ad0535e9b21b52478d2/epas/epas/WikiScreenShots/Student/AcceptOffer/AcceptOffer2.png)

The student is then redirected to a page where they can either accept or reject the offer to work on the project they applied for. THis can be seen below.

![Accept Offer3](https://github.com/johnayambali/EPAS-Project-/blob/e7d948dd2bc3e8b9d3e79ad0535e9b21b52478d2/epas/epas/WikiScreenShots/Student/AcceptOffer/AcceptOffer3.png)


Current Code for Accepting Project Offer:
* Code for accepting project offer _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/application_form.html) (Same HTML for adding application).

* Code for accepting project offer _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L286).

* Code for accepting project offer _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L25).


***

### View current project(s) assigned to them

The EPAS allows students to view all the projects they are currently working on on one page. If the student is logged in they can see the My Projects page in their navigation bar. By clicking on this, the student will be redirected to a page that displays all of the projects they are assigned to that are not completed and active. If there are no projects, then they will be prompted with a message to apply to a project.

This function can be seen below.


![View Projects](https://github.com/johnayambali/EPAS-Project-/blob/e7d948dd2bc3e8b9d3e79ad0535e9b21b52478d2/epas/epas/WikiScreenShots/Student/ViewMyProjects/ViewMyProjects.png)

Current Code for Viewing Current Projects:
* Code for viewing their assigned projects _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/myprojects.html).

* Code for viewing their assigned projects _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L67).

* Code for viewing their assigned projects _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L12).

## Program Director
A program director who is also a professor also has all the same functionalities as a regular professor. Below is just what functionality they have on top of being a professor.

### View all Projects Waiting Approval

The EPAS allows a Project Director to view all of the projects that are waiting approval. A project waits for approval once a Professor has chosen a student and the student has accepted the offer. When the Program Director is logged in, they can view the list of projects waiting approval by going to the Project Approval page. The professor can then choose which project matches they want to approve.

This function can be seen below.
![Project Approval](https://github.com/johnayambali/EPAS-Project-/blob/e7d948dd2bc3e8b9d3e79ad0535e9b21b52478d2/epas/epas/WikiScreenShots/ProgramDirector/WaitingApproval/WaitingApproval.png)

Current Code for Viewing Projects Waiting for Approval:
* Code for viewing projects waiting approval _html_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/templates/projectListing/home_director.html).

* Code for iewing projects waiting approval _view_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/views.py#L55).

* Code for iewing projects waiting approval _url_ can be found: [here](https://github.com/johnayambali/EPAS-Project-/blob/462f55fea51798a08ca01fb13195a7ce834f8aa3/epas/projectListing/urls.py#L11).

***

### Approve Projects

The EPAS allows a Project Director to approve a project once a Professor has chosen a student and the student has accepted the offer. When the Program Director is logged in, they can approve a project by going to the Project Approval page. The professor can then choose which project matches they want to approve. They will be brought to a page to confirm the approval. Once the project approval has been made, the student who applied will automatically be associated to the project as the student attribute. 

This function can be seen below.
![Approve Project](https://github.com/johnayambali/EPAS-Project-/blob/e7d948dd2bc3e8b9d3e79ad0535e9b21b52478d2/epas/epas/WikiScreenShots/ProgramDirector/Approve/Approve.png)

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

