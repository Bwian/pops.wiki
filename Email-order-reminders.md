#### Card
**As an administrator I want to send automatic reminders so that incomplete orders are followed up**

This user story is implemented under [this issue.](../issues/128)

#### Conversation
The system should send reminders to the creators of any orders which have had no activity for more than 30 days.  Each reminder should include a link to the order, its status, the last action date and the supplier name.  Multiple orders created by one user should be grouped on the one email and actions suggested depending on the order's status as follows:
* Draft - may need to be completed or deleted
* Submitted - waiting for authorisation
* Approved - waiting for an invoice to be forwarded to accounts

A summary of all the reminders should be sent to POPS administrators showing order id, status and creation date for each order and the name and email address of the creator.

Triggering the production of the report should be handled by the host systems queueing functionality.

See [this issue](../issues/128) for further discussion.

#### Confirmation
Replace this text with descriptions of workflows for testing