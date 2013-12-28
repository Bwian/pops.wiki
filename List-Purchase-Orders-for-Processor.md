#### Card
**As a processor I want to be able to list purchase orders so that I can process them**

This user story is implemented under [this issue.](../issues/6)

Related User Stories:
* [List Purchase Orders](../wiki/List-Purchase-Orders)

#### Conversation
When the role _Processor_ is selected from the drop-down list, purchase orders of status _Approved_ are displayed by default.  Other statuses may be selected by setting associated checkboxes.  

#### Questions
1. _Can the accounts officer see Draft and Submitted POs?_  The Accounts Officer should only see their own draft and submitted order like any other user. On the Review tab/screen they should only see approved orders.
2. _Does the accounts officer need to be able to filter the list by status?_ There will only be Approved and Processed orders on their Review page. Processed orders should be hidden unless an option is chosen to "Include Processed Orders". 
3. _Does the accounts officer need to be able to filter the list by user?_  This is not important but it would be good to have a search option on this field.
4. _Does the accounts officer need to be able to filter the list by manager?_  This is not important but it would be good to have a search option on this field.
5. _Can the accounts officer approve purchase orders?_  The Accounts Officer would not generally be an approver however if the Finance Manager is in the role of the Accounts Officer to process an invoice there should be a safeguard to ensure that one person can not both Approve and Process the same order. It could simply be a check that returns an error message or disables the Process button if it has been approved by the same user. 

#### Confirmation
Replace this text with descriptions of workflows for testing