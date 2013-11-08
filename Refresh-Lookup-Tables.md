#### Card
**As an administrator I want to refresh data from MYOB tables so that users can fill out purchase orders correctly**

This user story is implemented under [this issue.](../issues/18)

Related User Stories:
* [Data from MYOB Exo](./Data-from-MYOB-Exo) 

#### Conversation
Administrator controlled functions should refresh data in the POPS tables which contain information from the MYOB database.  Refresh should be done by scanning the relevant MYOB table and updating existing or inserting new records in the associated POPS table. 

#### Questions
1. _Is information often deleted from the associated MYOB tables?_  Answer here ...
2. _How critical is it that deleted records no longer be available for selection?  What would happen if say a non-existent supplier number was passed to the accounts system during purchase order processing?_  Answer here ...

#### Confirmation
Replace this text with descriptions of workflows for testing