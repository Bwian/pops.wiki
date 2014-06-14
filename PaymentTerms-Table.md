#### Card
**As any user I want the payment date to be calculated using rules in the CREDIT_STATUSES MYOB table**

This user story is implemented under [this issue.](../issues/26)
Discussion around calculation of payment date can be found under [this issue.](../issues/25) 

Related User Stories:
* [Data from MYOB Exo](../wiki/Data-from-MYOB-Exo)
* [Create New Purchase Order](../wiki/Create-New-Purchase-Order)

#### Conversation
PaymentTerm.id is stored as a foreign key against the Supplier and used to set the payment date when creating a purchase order.  The initial data for the payment_terms table and Supplier.payment_term_id is supplied from Exo.  Functions to edit and display a list of credit statuses should also be supplied. 

The following columns are required (the corresponding CREDIT_STATUSES column names are in upper case):
* id (STATUSNO)
* name (STATUSDESC)
* factor (CREDIT_FACTOR)
* status (A-ctive, D-eleted, N-ew)

Sample data may be found [here.](../blob/master/db/MYOB%20data/credit_statuses.csv)

#### Confirmation
Replace this text with descriptions of workflows for testing