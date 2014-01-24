#### Card
**As any user I want to be able to sort purchase orders**

This user story is implemented under [this issue.](../issues/37)

Related User Stories:
* [List Purchase Orders](../wiki/List-Purchase-Orders) 

#### Conversation
Clicking on a column heading sorts purchase orders by that column in ascending order.  Clicking on it again changes the order to descending.  A visual indicator (up and down arrow) next to the column heading shows the sort order. Secondary sort order is descending by date created.

#### Questions
1. _Do we need to be able to sort by multiple columns? If so, how do we determine the primary sort key?_ Don't need to sort by multiple columns however it would be frustrating to sort by supplier and then find that there is no other pattern to the results. Maybe whatever column is chosen as the primary sort key, the secondary sort key is always the date or purchase order number. 
2. _Is sorting by multiple keys something we could leave for an Advanced Search form?_  A search, if it is narrow enough, may still only need one sort column. One page of results would not need complex sorting.

#### Confirmation
Replace this text with descriptions of workflows for testing