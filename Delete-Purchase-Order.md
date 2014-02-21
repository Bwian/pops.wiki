#### Card
**As any user I want to delete Purchase Orders which are no longer needed**

This user story is implemented under [this issue.](../issues/49)

Related User Stories:
* [Notify Creator and Approver of Changes to Purchase Order](../wiki/Notify-Creator-and-Approver-of-Changes-to-Purchase-Order)
* [Track Changes to Purchase Order](../wiki/Track-Changes-to-Purchase-Order)
* [Edit Purchase Order](../wiki/Edit-Purchase-Order)

#### Conversation
POs are deleted using the form on which they are [created](Create-New-Purchase-Order).  A _Delete_ button on the order form prompts the user to approve the deletion.  The _Delete_ button is only displayed under certain conditions.  These conditions are the same as for [editing a purchase order](../wiki/Edit-Purchase-Order).

Purchase orders should be physically deleted from the database, along with their associated items.

#### Questions
1. _Should we physically or logically delete the purchase order?_  Logical deletion might make tracking easier as all tracking is then tied to an actual order.  However, we would then need to add a mechanism for displaying deleted orders so that the user can drill down into the tracking information.  A better solution might be to have a separate tracking form which allows the user to search by multiple criteria including order id.  It could default to the most recent order the user has accessed.  This would preclude the need for yet another button on the order form.

#### Confirmation
Replace this text with descriptions of workflows for testing