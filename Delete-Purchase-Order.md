#### Card
**As any user I want to delete Purchase Orders which are no longer needed**

This user story is implemented under [this issue.](../issues/49)

Related User Stories:
* [Notify Creator and Approver of Changes to Purchase Order](../wiki/Notify-Creator-and-Approver-of-Changes-to-Purchase-Order)
* [Track Changes to Purchase Order](../wiki/Track-Changes-to-Purchase-Order)

#### Conversation
POs are edited on the same form as they are [created](Create-New-Purchase-Order).  An _Edit_ button on the order or item form opens the form in edit mode.  The _Edit_ button is only displayed under certain conditions: 
* _Creator_ - Can only delete POs created by them which are still in Draft mode
* _Approver_ - Can only delete POs created by them which are still in Draft or POs Submitted to them for Approval 
* _Processor_ - Can only change POs which have been Approved  
* A _processed_ record cannot be deleted.

#### Questions
1. _This is the questions_  Answer here ...

#### Confirmation
Replace this text with descriptions of workflows for testing