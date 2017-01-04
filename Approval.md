#### Card
**As an approver I want to approve submitted Purchase Orders so that they can be processed**

This user story is implemented under [this issue.](../issues/10)

#### Conversation
The _approver_ opens Submitted POs, modifies them if necessary, and sets the status to Approved.  If the approvers approval_limit column is populated, the PO total must not exceed approval_limit.

#### Questions
1. _How should the user be notified that the PO has been approved?_  An individual email for each approval would be best in this case. Maybe it could attach the approved purchase order for printing or emailing?
2. _What happens if the manager decides not to approve the PO?_  It reverts to draft, flagged as returned with a note from the manager somewhere in the document.
3. _Can a manager approve his/her own purchase order?  If not, who does it?_  Yes. A manager can approve his/her own purchase orders unless they are for personal reimbursement or personal benefit (ie travel, accommodation, office equipment). This is policed by the Accounts department as sometimes managers forget and I can't think of any way to build this check into the system.

#### Confirmation
Replace this text with descriptions of workflows for testing
