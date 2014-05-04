#### Card
**As an administrator, I want to maintain a database of users so that I can limit access to the system to authorised users**

This user story is implemented under [this issue.](../issues/15)

Related User Stories:
* [Authentication](../wiki/Authentication) 

#### Conversation
The Users table contains the standard stuff you would expect to find plus flags for the various user [roles](./Actors-for-User-Stories) a default approver id and filter strings for programs and accounts.  The table creation script can be found in the [schema creation script](../blob/master/db/schema.rb) under _create table "users"_.

#### Confirmation
Replace this text with descriptions of workflows for testing