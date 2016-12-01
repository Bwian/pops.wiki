#### Card
**As an administrator I need a receipting step between the [approval](../wiki/Approval) and [processing](../wiki/Processing) steps to enforce the use of purchase orders.** 

**As a general user I want to flag purchase orders as Received so that they may be processed.**  

This user story is implemented under [this issue.](../issues/136)

Related User Stories:
* [Processing](../wiki/Processing)
* [Blanket Purchase Orders](../wiki/Blanket-Purchase-Orders) 

#### Conversation
To enforce the use of purchase orders, a receipting step is needed between the approval and processing steps. This will confirm that goods or services have been received before payments are processed.  The workflow should be as follows:
  1. After the order has been [approved](../wiki/Approval), a Receive button will appear on the orders form.
  2. All unreceived items along with the outstanding amounts and a checkbox for each item will be displayed.  The checkboxes will default to checked.  Previous _receipt_ records will also be displayed for information purposes.
  3. Allow the user to change the setting of the checkboxes and reduce the amount for an item.
  4. Allow the user to enter a comment.
  5. On pressing the OK button, POPS will: write a _receipts_ record for each checked item; write a _notes_ record to audit the action, including any user-supplied comment; and set the order status to Received.

The order is now ready to be [Processed](../wiki/Processing).  [Blanket Purchase Orders](../wiki/Blanket-Purchase-Orders) will work the same way except that the [processing](../wiki/Processing) step will be automatic. 

Restrictions on changes to purchase orders with a status of Received include:
* Only an Approver or Processor can set an order back to Approved.  Any active _receipts_ records will be deleted.
* Only a Processor can add new items to an order

The person who approved the order cannot receive it.

#### Confirmation
Replace this text with descriptions of workflows for testing