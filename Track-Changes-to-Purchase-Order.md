#### Card
**As any user I want to track changes to a purchase order so that an audit trail exists**

This user story is implemented under [this issue.](../issues/41)

Related User Stories:
* [Edit Purchase Order](../wiki/Edit-Purchase-Order)
* [Display Audit Records](../wiki/Display-Audit-Records)

#### Conversation
When a submitted or approved purchase order (or any associated item) is changed or deleted, an audit record containing the date and time of the change, the column name and its original contents is written to the audits table. Audit records are linked to their associated order by the audits.order_id column.  This will result in orphan Audit records if orders are physically deleted.

_BC: 20/2/2014 - Don't do anything with this yet.  A better way to handle this might be to convert the order to XML or JSON using ActiveRecord Serialization and store the original.  The XML could then perhaps be used to drive the PDF production and display the original and new PO side by side.  Might be able to highlight the changes too._ 

Changes to Draft purchase orders are not tracked.  Changes of status from Submitted to Approved and from Approved to Processed are not tracked.

#### Questions
1. _Should we physically delete purchase orders or just flag them as logically deleted (e.g. set status to X)?_  See discussion under [Delete Purchase Order](../wiki/Delete-Purchase-Order).
2. _If the purchase order is set back to Draft by the Approver, do subsequent changes by the Creator to the Draft need to be tracked?_  I would like to be able to follow all changes and notes from Creation to Processing. The primary need is to track changes following approval. It is not such a high priority to track changes made prior to approval however this would be ideal if possible. My suggestion in one of the other notes is that any changes are added to the audit trail and any internal notes are also added to the audit trail and that this list is displayed at the bottom of each purchase order. I picture this being a list that is automatically added to when an approver or processor makes a change and has a text box for anyone to add a note to the audit trail in the footer of each purchase order screen like Github has a space to Write a small message explaining this change.

#### Confirmation
Replace this text with descriptions of workflows for testing