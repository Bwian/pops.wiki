#### Card
**As a creator I want to submit a completed purchase order for approval so that it can be processed**

This user story is implemented under [this issue.](../issues/9)

#### Conversation
Once a Purchase Order is complete, a Submit button on the Create/Edit form will change the status to Submitted and queue it for approval by an approver.

The submit button should not be displayed if there are no items attached to the order.
The edit button should not be displayed if the status is Submitted and the current user is not the approver.

Submitting an order should fail and produce an error message if:
* no approver is selected
* the approver is the same as the creator

#### Questions
1. _How is the manager selected?  What if (s)he is not available?  Should the user be able to change the manager on a Submitted PO?_  We have a limited list of approvers (Managers and Coordinators) so they could be selected from a drop down list. Maybe each user could assign a default approver (ie their manager). It should be possible for a user to "Unlock" a submitted purchase order for editing to correct a mistake or change the approver and resubmit. This would need to ensure that the manager does not have it open to approve at the same time. 
2. _Is the manager notified that POs are waiting to be approved?  If so, how?_ Yes, I think that each manager should receive notification that there are POs waiting to be approved. This could be a daily email summary as I'm sure users will let their manager know personally if there is anything urgent. 

#### Confirmation
Replace this text with descriptions of workflows for testing