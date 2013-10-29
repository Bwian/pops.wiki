#### Card
**As a manager, I want to be able to list purchase orders so that I can approve them**

This user story is implemented under [this issue.](../issues/5)

Related User Stories:
* [List Purchase Orders](../wiki/List-Purchase-Orders)

#### Conversation
Replace this text with implementation notes 

#### Questions
1. _Does the manager need to be able to filter the list by status?_  I think that a separate page or tab should be used to separate the manager's own purchase orders from those submitted to the manager for approval. On the approval page it could filter by status including combinations such as "Submitted and Approved", "All", "Processed Only" and to be able to sort by any field and filter by search terms.
2. _Does the manager need to be able to filter the list by user?_ I don't think this is necessary as long as it is possible to search and sort by any column.

One way I have seen this done is to have a search box above each column and an option to sort asc or desc on that column. This allows for searching on one field or multiple fields to narrow down the search. It would be good if we could get tricky enough to include parameters such as >100 and <200 in the search box.

#### Confirmation
Replace this text with descriptions of workflows for testing