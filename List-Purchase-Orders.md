#### Card
**As any [actor](Actors-for-User-Stories) I want to list purchase orders so that I can check on their status**

This user story is implemented under [this issue.](../issues/3)

Related User Stories:
* [List Purchase Orders for Creator](../wiki/List-Purchase-Orders-for-Creator)
* [List Purchase Orders for Approver](../wiki/List-Purchase-Orders-for-Approver)
* [List Purchase Orders for Processor](../wiki/List-Purchase-Orders-for-Processor)
* [Filter Purchase Orders by Selected Statuses](../wiki/Filter-Purchase-Orders-by-Selected-Statuses)
* [Sort Purchase Orders](../wiki/Sort-Purchase-Orders)

#### Conversation
The purchase order list should contain the following information:
* Purchase Order No 
* Supplier name 
* Invoice No 
* Amount 
* Date created  
* Creator
* Date authorised
* Authoriser 
* Status

Drop-down list containing valid roles (Creator/Approver/Processor) sets default search parameters.  (see individual stories for each role).  Default status filters may be overridden as documented in [this story.](../wiki/Filter-Purchase-Orders-by-Selected-Statuses)  

Purchase orders may be sorted as documented in [this story.](../wiki/Sort-Purchase-Orders)

Purchase orders must be in one of the following statuses:
* _Draft_ - saved but not submitted
* _Submitted_ - with a manager for approval.  No longer editable.
* _Approved_ - approved by manager and available for printing.
* _Processed_ - in the accounts system ready for payment.

The table creation script can be found in the [schema creation script](../blob/master/db/schema.rb) under _create table "orders"_.

#### Questions
1. _What information is required on each line?_ Order No; Invoice No, Supplier, Amount, Creator/Approver, Status
2. _Is different information required depending on the Actor?_ Yes, Creator list would need to show Approver and not creator, Approver list would need to show Creator and not Approver, Processor list would need to show Creator (maybe).
3. _Is there another status between Approved and Processed? eg. Would the Accounts Officer want to put a PO on hold while investigating a problem or would it just be left as Approved?_  We need to include a workflow for orders to be rejected maybe because the manager does not approve or the approval was invalid (ie personal expenditure). This may just need an ability to add notes and demote it to its previous status for editing and resubmission. 
4. _Is there another status after Processed (e.g. Complete) or is this the end point?_  Once processed it will be sent to the accounting system so no further changes should be allowed.

[AS] I think that we should have separate screens for the functions of Submit / Approve / Review. These could be separate tabs showing only orders that have been created by the user under "Submit" and only orders that have been referred for approval under "approve" and only approved orders under "Review. Each tab could have an indicator of how many are submitted but not approved.

[BC] I think you actually mean screens for different statuses. Let's move this to a different story at some point and get the basic functionality happening first.  You might find that there's no need for it - how many POs will a particular user or even a manager have active at any one time?

#### Confirmation
Replace this text with descriptions of workflows for testing