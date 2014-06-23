#### Card
**As a user I want the payment date calculated automatically so that invoices are paid at the correct time**

This user story is implemented under [this issue.](../issues/25)

Related User Stories:
* [User Story](../wiki/User-Story) - remove if not needed 

#### Conversation
Payment date is recalculated and displayed on the order form according to the following rules:
* if the supplier does not have a payment_terms record, payment date is set to invoice date + 30 days
* if the payment_terms factor is positive, payment date is set to invoice date + factor days
* if the payment_terms factor is negative, payment date is set to the next month with the absolute value of factor used as the day of the month.

_Note that this interpretation of the calculation rules is yet to be confirmed.  See [this issue](../issues/25) for further discussion _ 

#### Questions
1. _This is the question?_  Answer here ...

#### Confirmation
Replace this text with descriptions of workflows for testing