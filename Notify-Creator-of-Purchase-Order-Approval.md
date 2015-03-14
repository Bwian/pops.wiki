#### Card
**As an approver I want to notify the creator when a purchase order is approved so that the supplier can be notified**

This user story is implemented under [this issue.](../issues/38)

Related User Stories:
* [Approval for Processing](../wiki/Approval-for-Processing) 

#### Conversation
When a purchase order is approved a PDF copy of it is emailed to the creator.  If the creator doesn't have an email address, the approver is notified by an error message.

#### Questions
1. _Does the approver need to customise the email before it is sent?_  No
2. _Should the email still be created if the Creator and Approver is the same person?_  Yes. It could still be useful for forwarding to a supplier.

#### Confirmation
Replace this text with descriptions of workflows for testing