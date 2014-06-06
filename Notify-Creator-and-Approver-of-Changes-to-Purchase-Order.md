#### Card
**As a Processor or Approver I want to notify the previous user of changes to the purchase order so that (s)he can take appropriate action**

This user story is implemented under [this issue.](../issues/42)

Related User Stories:
* [Edit Purchase Order](../wiki/Edit-Purchase-Order) 

#### Conversation
When the purchase order is modified by someone other than the creator, the users down the chain are notified.  (i.e. if the processor changes the order, the approver and creator is notified; if the approver changes the order, the creator is notified).  The user changing the purchase order may optionally add notes to the order, then a copy of the order is emailed to the appropriate user.  This includes when the processor or approver downgrades the status to return the order for review. 

Emails should be sent when notes are added to the Order record or when the status is downgraded from Approved to Submitted or from Submitted to Draft.  The body of the email should consist of a dump of the notes records attached to the order in reverse chronological order.  

#### Questions
1. _If the processor changes the order should the creator also be notified?_  Yes. The creator is probably the most necessary person to notify so that they can change their processes if necessary.
2. _Do the changes need to be identified or is the new order enough?_ I think that there are three options: (1) Approved with no changes: Email goes to Creator indicating approval. (2) Approved with changes or Rejected: Email needs to include the Event and I think that any change or rejection should include a note. This note could be included in the email rather than trying to include the audit trail in an email.
3. _Does the user need to edit the email before it is sent?_ No. User can add anything to say as a note.
4. _Should internal notes be printed on the purchase order in this circumstance?_  No. Better to have internal notes on the screen. Would it be an option just to have internal notes added to the audit trail and display the audit trail at the bottom of the purchase order screen so that anyone can read what has happened and why it has been changed or rejected?

#### Confirmation
Replace this text with descriptions of workflows for testing