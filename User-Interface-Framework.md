#### Card
**As any user, I want to be presented with a standard user interface so that the system is easy to use**

This user story is implemented under [this issue.](../issues/16)

#### Conversation
##### Framework
The POPS user interface is built on [Twitter Bootstrap 3.0](http://getbootstrap.com/) which provides standardised navigation and component styling.

##### Navigation
The navigation bar at the top of the form uses links to frequently used options on the bar itself and drop-down lists for less frequently used options.

##### Maintenance Forms
The maintenance forms (including the Orders form) use a standard structure consisting of:
* an index form which provides a list of records from the particular table
* forms which allow the creation, editing and display of individual records.  

The maintenance forms all use a common structure but displayed controls vary from form to form as follows:
* The display form (_show_) is accessed by clicking on a link from a record on the index form - usually the first column.  All fields are read-only.  If the user has permission to modify the record, _Edit_ and _Delete_ buttons are added to the form.
* The _new_ form is accessed by clicking the _New_ button in the _index_ form's heading.  The standard form is displayed with field input enabled.  A _Create_ button stores the record and returns control to the index form.
* The _edit_ form is accessed from the _Edit_ button on the _show_ form. The standard form is displayed with field input enabled.  An _Update_ button stores the record and returns control to the index form.  
* All forms contain a _List_ button which returns control to the index without saving changes to the record.  

#### Confirmation
1. Log in as a user with admin access.
2. Select _Users_ from _Admin_ dropdown in navigation bar and ensure index form is displayed
3. Click on _New_ to create new record.  Save record by clicking on _Create User_ and ensure new user is displayed on index form.
4. Click on user code of newly created record in index form and ensure User form displayed along with _Edit_, _Delete_ and _List_ buttons. Ensure fields cannot be updated.  Click on _Edit_.  
5. Make changes, click on _List_ button and ensure unchanged record is presented on index form.
6. Repeat 3, make changes and click on _Update User_ button and ensure changed record is presented on index form.
7. Repeat 3, click on _Delete_ and ensure that deleted record is no longer presented on index form.
8. Log out by clicking on _Logout_ in navigation bar and log in as user without admin access.
9. Select _Users_ from _Admin_ dropdown in navigation bar and ensure index form is displayed without _New_ button.
10. Click on user code of a record in index form and ensure User form displayed along with only _List_ button. Ensure fields cannot be updated.  Click on _List_ and ensure index form is displayed.