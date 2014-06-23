#### Card
**As a creator I want to print orders so that they can be sent to suppliers**

This user story is implemented under [this issue.](../issues/46)

Related User Stories:
* [Create Purchase Order PDF](../wiki/Create-Purchase-Order-PDF)

#### Conversation
The orders screen should contain a Print button, allowing the approver or creator the opportunity to print the corresponding PDF. (see [Create Purchase Order PDF](../wiki/Create-Purchase-Order-PDF))  Draft or Submitted orders should indicate that the order has not been approved with a watermark reading "Unauthorised" and the approver's name should not be displayed.

Implementation consists of displaying the PDF and using the browser or PDF reader print dialog. 

Original purchase order example can be found [here.](https://github.com/Bwian/pops/blob/master/docs/Purchase%20Order%20Requisition.pdf?raw=true)

#### Questions
1. _Are there situations where printing a Draft or Submitted order is needed?  If so, should the printed order be identified differently?_ Yes - indicate the PO is unapproved - watermark?
2. _Should there be a warning before printing a Processed order?  Draft?  Submitted?_ 

#### Confirmation
Replace this text with descriptions of workflows for testing