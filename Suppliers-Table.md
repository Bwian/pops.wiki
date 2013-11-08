#### Card
**As any user I want to be able to select suppliers from the CR_ACCS MYOB table**

This user story is implemented under [this issue.](../issues/19)

Related User Stories:
* [Data from MYOB Exo](../wiki/Data-from-MYOB-Exo)

#### Conversation
The primary purpose of the data is for display in a dropdown list to select a supplier when creating a purchase order.  A function to display a list of suppliers should also be supplied.

The following columns are required (the corresponding CR_ACCS column names are in upper case):
* _id_ (ACCNO)
* _name_ (NAME)
* _address1_ (ADDRESS1)
* _address2_ (ADDRESS2)
* _address3_ (ADDRESS3)
* _phone_ (PHONE)
* _fax_ (FAX)
* _email_ (EMAIL)
* _tax_rate_id_ (TAXSTATUS)

Sample data may be found [here.](../blob/master/db/MYOB%20data/suppliers.csv)

#### Confirmation
Replace this text with descriptions of workflows for testing