#### Card
**As any user, I want to edit Purchase Orders so that they can be corrected or completed**

This user story is implemented under [this issue.](../issues/8)


#### Conversation
POs are edited on the same form as they are [created](Create-New-Purchase-Order).  The following restrictions apply:
* _User_ - Can only change POs created by them which are still in Draft mode
* _Manager_ - Can only change POs created by them which are still in Draft or POs Submitted to them for Approval 
* _Accounts Officer_ - Can only change POs which have been Approved  

#### Questions
1. _Will a manager need to be able to set the status back to Draft to return the PO to the originating user?_  Answer here ...
2. _Should changes to the PO be tracked?  When?  How?_  Answer here ...
3. _If the PO is changed by someone other than the user who created it, should the original user and/or manager be notified?_  Answer here ...
4. _Is the Accounts Officer allowed to create Purchase Orders?_  Answer here ...
5. _What will/could happen if the Accounts Officer changes an Approved PO which has already been printed?_  Answer here ...

#### Confirmation
Replace this text with descriptions of workflows for testing