#### Card
**As an Administrator I want to restrict functionality by role so that only authorised staff can perform certain operations**

This user story is implemented under [this issue.](../issues/12)

Related User Stories:
* [Edit Purchase Order](../wiki/Edit-Purchase-Order)
* [Delete Purchase Order](../wiki/Delete-Purchase-Order)  
* [Authentication](../wiki/Authentication) 

#### Conversation
A user's role determines some of the operations (s)he can perform:
* restrictions on changing a purchase order are documented [here.](../wiki/Edit-Purchase-Order)
* restrictions on the ability to change the state of a PO are documented below
* only _administrators_ can alter user records or perform other admin functions
* only users with User.creator set to true can create orders (New Order button active)

Order State changes:
* a _creator_ can only change state from Draft to Submitted - or retrieve it from Submitted to Draft to change a code or an authorising manager.
* only an _approver_ can change state from Submitted to Approved - or Submitted to Draft to request user changes.
* only a _processor_ can change state from Approved to Processed - or Approved to Submitted for an _approver_ to edit and re-approve.
* the same user can't approve and process the same order

TODO: add other state changes once questions on other process stories are answered.  

See [Edit Purchase Order](../wiki/Edit-Purchase-Order) for authorisation of editing functionality.
See [Delete Purchase Order](../wiki/Delete-Purchase-Order) for authorisation of deleting functionality.

#### Questions
1. _Can a user have multiple roles or are they implicit in the hierarchy?_  Every staff member needs to be able to submit purchase order requests. Only authorised approvers can approve (along with rights to submit). Only Accounts Officers can Process (along with rights to submit). Only Finance Manager can submit, approve and process but not approve and process the same purchase order.

#### Confirmation
Testing of authorisation of admin functions is covered in [User Interface Framework](./User-Interface-Framework).