#### Card
**As any user I want to be able to select general ledger account codes from the GL_ACCS MYOB table**

This user story is implemented under [this issue.](../issues/20)

Related User Stories:
* [Data from MYOB Exo](../wiki/Data-from-MYOB-Exo)

#### Conversation
The primary purpose of the data is for display in a dropdown list to select an account code when creating a purchase order line item.  A function to display a list of account codes should also be supplied.

The following columns are required (the corresponding GL_ACCS column names are in upper case):
* id (ACCNO)
* name (NAME)
* tax_rate_id (TAXSTATUS) 

Sample data may be found [here.](../blob/master/db/MYOB%20data/accounts.csv)

Only records with ACCNO in the range 1000-1999 and 4000-4999 should be displayed.

#### Confirmation
Replace this text with descriptions of workflows for testing