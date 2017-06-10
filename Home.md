# ngmDevWorkflow
Development workflow and pilot for djagno-angular xlsforms web application framework

## Business Requirement
A web application framework is required that enables a system administrator to deploy an online reporting system for a real-time reporting workflow.

### User
The user requires the following functionality;
* Register to the system with the ability to select from a list of any available and existing groups as defined by the system admin
* View and update user profile
* View user activity history feed
* Post messages to a group board
* Complete survey forms as as defined by the system admin

### System Administrator
For a system administrator the following functionality is required;
* 


The system should enable registered users to be assigned to groups that the administrator can create and manage. The ability to add sub-groups is also required. Within these groups, the SA should then be able to upload an [XLSForm] that generates into [Django models] and HTML5 forms that alert the user and requires submission.

A basic user should be able to register to existing groups, of which the group focal point will provide clearance before access is provided. Once registered, the user should be able to view and update their profile which will include a history feed. The user will also have access to their reports submitted in order to add, edit and delete submissions.

From the admin interface, the SA should be able to view the results of submissions in tabluar and graphic form. The table will contain each entry including any link. The graphic format will summarise indicators and aggregate information.

This task will be broken into 4 main objectives;


[XLSForm]: http://xlsform.org/
[Django models]: https://docs.djangoproject.com/en/1.9/topics/db/models/