# Future Development

## All Users

**Login and Account Authentication**

Login and create account through Uottawa authentication system for secure connection and automatic role assignment.

**View Profile**

Display detailed user information. Allows student to link resume and Linkedin url.

**Update Profile**

Allows user to update profile information.

**Filter projects by course**

Add a filter in home page to filter the displayed project by the course number.

**Filter projects by tags**

Add a filter in home page to filter the displayed project by tags.

## Professor
**View student proposed projects**

Add a new view containing a list of the student's proposed projects.

**View corporate proposed projects**

Add a new view containing a list of the corporate proposed projects.

**Add tags to project**

Add a field in the project creation form or update form that allows to add predefined tags to projects.

**Activate/Deactivate project**

Add an option in My Project tab to activate/deactivate a project.

**Allow a project to be available in multiple courses**

Add an option in the project creation form or update form to add multiple courses to a project.

**Download excel of all applications**

Add an option to download an excel file for all project applications.


## Student

**Upload Additional Documents for Application**

Add the option for student to upload documents when applying to projects.

**Propose their own project**

Add a new view for the students to propose their own project, including a project creation form, update form. This will then be passed on to professors to Take/Drop the project.


## Corporate Account

**Propose their own project**

Add a view for corporate account to propose their own project, similarly to the student's proposal, which will include a project creation form and an update form. This will then be passed on to professor to take or not the project. 

## Program Director

A program director who is also a professor also has all the same functionalities as a regular professor. Below is just what functionality they should have on top of being a professor.

**Approve Student Proposed Projects**

Add a view for the program director to see a list of proposed projects, and add the option to approve/disapprove a student's proposed project.

**Approve Corporate Proposed Projects**

Add a view for the program director to see a list of proposed projects, and add the option to approve/disapprove a corporate's proposed project. 

## System
**Offer Multiple Courses**

The system should be able to support all project based courses. Currently, the EPAS only works with 4900, but it should be able to offer projects for all project based courses in the future.

**Add course table**

Since EPAS should support all course based courses, there should be a Course model (table) added to the database. This model would need to contain any logic needed for each course, including max number of students, or max term length information.

**Sort applications by project for professors**

For the professors application page, they should be able to see the applications sorted by each project. So if a professor has multiple projects, they should be able to see the applicants for each. Right now there is no order in how the applications are sorted, so their should be a function for this added.

**Page to list all professors who you have contact directly for a project**

Some professors do not add their projects to the EPAS and would prefer for students to contact them directly. Therefore a page should be created that displays a list of these professors and their contact information so that students can reach out to them as well.

**Allow group applications**

There will need to be a decision made on how group applications are handled. One option is to have additional fields in the application form to add additional group members. So there could be one student who applies for their group, but there should be space for them to add information about their team members including names and contact information.

## Notifications

The EPAS will eventually contain notifications that will be sent to all users after certain acctions occur. Below is a list of different notifications that need to be implemented sorted by user type.

**Student**
* When application decision has been made
* When project match has been approved
* When decision on project proposal is made

**Professor**
* When new application has been received
* When student has accepted offer
* When student has declined offer
* When project should be deleted/reviewed at end of semester
* When project match has been approved

**Program Director**
* When project match is waiting approval
* When student proposed project is waiting approval
* When corporate proposed project is waiting approval

**Corporate Account**
* When decision on project proposal is made