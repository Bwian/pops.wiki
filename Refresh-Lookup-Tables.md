#### Card
**As an administrator I want to refresh data from MYOB tables so that users can fill out purchase orders correctly**

This user story is implemented under [this issue.](../issues/18)

Related User Stories:
* [Data from MYOB Exo](./Data-from-MYOB-Exo) 

#### Conversation
Administrator controlled functions should refresh data in the POPS tables which contain information from the MYOB database.  Refresh should be done by scanning the relevant MYOB table and inserting new records into the associated POPS table.  New records should be inserted with status 'N' (new).  Existing records should not be updated.  The user should be notified of the number of records processed and inserted.   

#### Questions
1. _Is information often deleted from the associated MYOB tables?_  Creditors are not deleted but maybe once a year we might move all historical data to a new cost centre or account code and delete or rename the old code.
2. _How critical is it that deleted records no longer be available for selection?  What would happen if say a non-existent supplier number was passed to the accounts system during purchase order processing?_  I imagine that if a non existent supplier, cost centre or account code was sent to Exo it would fail or create a record that is not linked to a supplier and can not be paid. It might be good to include a verification system and an error report if a data is not valid or fails due to network failure etc. If the concern is around caching data then maybe we could have a manual system to refresh the cache in the rare event that codes are deleted or moved. This process usually requires the involvement of external consultants to ensure that data is not lost or corrupted.
3. _There are a lot of suppliers (nearly 100) with more than one record in CR-ACCS. (eg. Sectrol has 6 and Rodd Locksmiths has 9!)  How do you want to handle these?_  Suppliers often set up duplicate accounts because their systems can not handle multiple branches or delivery addresses. I have printed the list of duplicates and we will add defining text to make these records unique.

#### Confirmation
Replace this text with descriptions of workflows for testing