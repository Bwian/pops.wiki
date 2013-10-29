#### Card
**As any [actor](Actors-for-User-Stories), I want to list purchase orders so that I can check on their status**

This user story is implemented under [this issue.](../issues/3)

Related User Stories:
* [List Purchase Orders for User](../wiki/List-Purchase-Orders-for-User)
* [List Purchase Orders for Manager](../wiki/List-Purchase-Orders-for-Manager)
* [List Purchase Orders for Accounts Officer](../wiki/List-Purchase-Orders-for-Accounts-Officer)

#### Conversation
The purchase order list should contain the following information:
* [TODO]

Purchase orders must be in one of the following statuses:
* _Draft_ - saved but not submitted
* _Submitted_ - with a manager for approval.  No longer editable.
* _Approved_ - approved by manager and available for printing.
* _Processed_ - in the accounts system ready for payment.

#### Questions
1. _What information is required on each line? Order No; Invoice No, Supplier, Amount, Creator/Authoriser, Status
2. _Is different information required depending on the Actor? Yes, Creator list would need to show Authoriser and not creator, Authoriser list would need to show Creator and not authoriser, Reviewer list would need to show Creator (maybe).
3. _Is there another status between Approved and Processed?  Would the Accounts Officer want to put a PO on hold while investigating a problem or would it just be left as Approved? Leaving as approved should be ok with the ability to add notes to the order to show any reason for delay or followup. 
4. _Is there another status after Processed (e.g. Complete) or is this the end point? Once processed it will be sent to the accounting system so no further changes should be allowed.

#### Confirmation
Replace this text with descriptions of workflows for testing