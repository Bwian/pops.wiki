#### Card
**As any user I want to edit Purchase Orders so that they can be corrected or completed**

This user story is implemented under [this issue.](../issues/8)

Related User Stories:
* [Notify Creator and Approver of Changes to Purchase Order](../wiki/Notify-Creator-and-Approver-of-Changes-to-Purchase-Order)
* [Track Changes to Purchase Order](../wiki/Track-Changes-to-Purchase-Order)
* [Purchase Order Change Amount Margin](../wiki/Purchase-Order-Change-Amount-Margin)

#### Conversation
POs are edited on the same form as they are [created](Create-New-Purchase-Order).  An _Edit_ button on the order or item form opens the form in edit mode.  The _Edit_ and _Add Item_ buttons are only displayed under certain conditions: 
* _Creator_ - Can only change POs created by them which are still in Draft mode
* _Approver_ - Can only change POs created by them which are still in Draft or POs Submitted to them for Approval 
* _Processor_ - Can only change POs which have been Approved  
* A _processed_ record cannot be edited.

Changing the dollar value of an Approved order should force the order to be reapproved if the final value is more than 10% greater than the approved value. See discussion [here](../issues/43).

To prevent the processor changing the approver, the approver dropdown should be disabled if the order has been approved.

#### Questions
1. _Will a manager need to be able to set the status back to Draft to return the PO to the originating user?_  Yes. This would also need to be flagged as returned in case the user thinks it is something else and allow for a notes section to say why the manager returned it.
2. _Should changes to the PO be tracked?  When?  How?_  Yes. Any field that is changed should record the original value and the updated value once recorded.
3. _If the PO is changed by someone other than the user who created it, should the original user and/or manager be notified?_  Ideally yes, others in the workflow should be notified of any changes.
4. _What risks are there if the Accounts Officer changes an Approved PO which has already been printed?_  There is an insignificant risk to changing date, coding or description. The Accounts Officer often has to change coding because users don't always realise that there is a more appropriate code to use. There is a risk in increasing the amount because the manager has approved up to a certain value in their budget and may not realise that the final cost was higher than expected or that their staff have added unauthorised purchases if the accounts officer increases the value without authorisation. Maybe a purchase order should revert to the manager for approval and processing disabled if the total has increased more than 10% over the approved value. 

#### Confirmation
Replace this text with descriptions of workflows for testing