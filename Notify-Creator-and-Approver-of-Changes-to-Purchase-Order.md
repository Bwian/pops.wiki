#### Card
**As a Processor or Approver I want to notify the previous user of changes to the purchase order so that (s)he can take appropriate action**

This user story is implemented under [this issue.](../issues/42)

Related User Stories:
* [Edit Purchase Order](../wiki/Edit-Purchase-Order) 

#### Conversation
When the purchase order is modified by someone other than the creator, the user next down the chain is notified.  (i.e. if the processor changes the order, the approver is notified; if the approver changes the order, the creator is notified).  The user changing the purchase order may optionally add notes to the order, then a copy of the order is emailed to the appropriate user.  This includes when the processor or approver downgrades the status to return the order for review.     

#### Questions
1. _If the processor changes the order should the creator also be notified?_  Answer here ...
2. _Do the changes need to be identified or is the new order enough?_ Answer here ...
3. _Does the user need to edit the email before it is sent?_ Answer here ...
4. _Should internal notes be printed on the purchase order in this circumstance?_  Answer here...

#### Confirmation
Replace this text with descriptions of workflows for testing