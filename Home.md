# ngmDevWorkflow
Development workflow & pilot for djagno-angular xlsforms web application framework

## Business Requirement
A web application framework is required that enables a system administrator to deploy an online reporting system for a real-time reporting workflow. 

## Objectives
The objectives of this pilot are as follows;
* Define the business requirements
* Define the functional requirements
* Define the application framework technology and libraries
* Define the local development environment & server environment
* Define the development workflow and deployment methodology

## Functional Requirements
The user access will be based on the following types;
* Group Coordinator
* User

### User
The User requires the following functionality;
* To register to the system with the ability to select from a list of any available & existing groups as defined by the system admin
* View & update personal profile & settings, including personal notifications
* View personal activity feed
* Post messages to associated groups
* View associated projects as defined by the system admin
* Select a project to view a list of submitted forms
* View, edit & submit survey forms of selected projects
* View aggregated survey data in graphic format to display indicators and trends that will summarise personal submissions.

### Group Coordinator
The group coordinator will act as system administrator and be responsible for group settings including notifications, managing the Users, User groups and projects. The group coordinator requires the following functionality;
* View & update personal profile & settings, including personal notifications
* View personal activity feed
* Grant access to newly registered Users 
* Assign registered Users to groups, including sub-groups
* View, update & delete profile of users within group
* View activity feed of users within group
* Set group settings, including notifications
* Post messages to associated group
* Delete messages from associated group
* Deploy a survey as a project to associated group 
* Select a project to view a list of submitted forms
* View, edit & submit survey forms of selected projects
* View aggregated survey data in graphic format to display indicators and trends that will summarise group submissions.

## Approach
The system should enable registered Users to be assigned to groups that the administrator can create and manage. The ability to add sub-groups is also required. Within these groups, the SA should then be able to upload an [XLSForm] that generates into [Django models] and HTML5 forms that alert the User and requires submission.




From the admin interface, the SA should be able to view the results of submissions in tabluar and graphic form. The table will contain each entry including any link. The graphic format will summarise indicators and aggregate information.

This task will be broken into 4 main objectives;


[XLSForms]: http://xlsform.org/
[Django models]: https://docs.djangoproject.com/en/1.9/topics/db/models/