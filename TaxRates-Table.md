#### Card
**As any user I want to be able to select program codes from the TAX_RATES MYOB table**

This user story is implemented under [this issue.](../issues/22)

Related User Stories:
* [Data from MYOB Exo](../wiki/Data-from-MYOB-Exo)

#### Conversation
The primary purpose of the data is for display in a dropdown list to select a tax rate when creating a purchase order line item.  Functions to edit and display a list of tax rates should also be supplied. 

The following columns are required (the corresponding TAX_RATES column names are in upper case):
* id (SEQNO)
* name (NAME)
* shortname (SHORTNAME)
* rate (RATE)
* status (A-ctive, D-eleted, N-ew)

Sample data may be found [here](../blob/master/db/MYOB%20data/tax_rates.csv).

#### Confirmation
Replace this text with descriptions of workflows for testing