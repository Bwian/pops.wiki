POPS requires the following actors:
* **Creator** - (All Staff) Creates and submits purchase orders for approval.
* **Approver** - (Manager or Coordinator) Edits and approves submitted purchase orders. Can also act as a user to create and submit purchase orders and approve the same unless for personal expenditure.
* **Processor** - (ie Accounts Staff) Reviews, edits and processes approved purchase orders. Can also act as a user and maybe an approver (ie Finance Manager) but can not both approve and review the same order.
* **Administrator** - System admin functions including user administration and report printing.
* **TBR Administrator** - Access to TBR services maintenance, file upload and all reports.
* **TBR User** - Access to manager summary and reports for associated services.

This user story is implemented under [this issue.](../issues/1)

#### Questions
1. _Will the auditors need access?_ I think that an Accounts Officer login would be ok for the auditors to review any processed purchase orders and confirm authorisation.
2. _Do you want to change **User** to **Submitter** in line with the generalisation of the other roles?_ I have played with the names a bit and have not settled on my final answer. What about Creator, Approver, Processor (for User, Manager, Accounts Officer)?