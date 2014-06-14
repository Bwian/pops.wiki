#### Card
**As any user I want to be able to select suppliers from the CR_ACCS MYOB table**

This user story is implemented under [this issue.](../issues/19)

Related User Stories:
* [Data from MYOB Exo](../wiki/Data-from-MYOB-Exo)

#### Conversation
The primary purpose of the data is for display in a dropdown list to select a supplier when creating a purchase order.  Functions to edit and display a list of suppliers should also be supplied.

The following columns are required (the corresponding CR_ACCS column names are in upper case):
* id (ACCNO)
* name (NAME)
* address1 (ADDRESS1)
* address2 (ADDRESS2)
* address3 (ADDRESS3)
* phone (PHONE)
* fax (FAX)
* email (EMAIL)
* tax_rate_id (TAXSTATUS)
* payment_term_id  (CREDITSTATUS)
* status (A-ctive, D-eleted, N-ew)

Sample data may be found [here.](../blob/master/db/MYOB%20data/suppliers.csv)

#### Confirmation
Replace this text with descriptions of workflows for testing