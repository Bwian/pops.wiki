#### Card
**As a general user I want to select common delivery addresses from a list so that I don't have to enter them each time**

This user story is implemented under [this issue.](../issues/91)

Related User Stories:
* [Create New Purchase Order](../wiki/Create-New-Purchase-Order) - remove if not needed 

#### Conversation
General users should be optionally be able to select from a drop-down list of standard delivery addresses to populate the order's delivery address field.  Once populated, the field can be modified.

Admin users should be able to add new standard delivery addresses to the _deliveries_ table.  The following columns are required:
* id
* name - string
* address - text
 
#### Confirmation
Replace this text with descriptions of workflows for testing