#### Card
**As an Administrator I want to deny access to unauthorised users so that the purchase order data is secure.**

This user story is implemented under [this issue.](../issues/13)

Related User Stories:
* [Authorisation](./Authorisation) 
* [Users Table and Maintenance Forms](./Users-Table-and-Maintenance-Forms)
* [Use Microsoft Active Directory for Authentication](../wiki/Use-Microsoft-Active-Directory-for-Authentication)

#### Conversation
Initially use basic custom authentication setup with login and encrypted password or possible open-source solutions.  Standard [Users table setup](./Users-Table-and-Maintenance-Forms) will still be used for authorisation if Microsoft Active Directory is used for authentication later.  For now, no password change mechanism will be implemented - password setup and changes will be handled by the admin user.

#### Questions
1. _Is the existing intranet secured by login and password?  If so, would it be better to try to hook into this for authentication purposes so that the user doesn't have to log in twice?_  Yes, the intranet retrieves user data from Microsoft Active Directory. It would be good to use this for authentication as long as managers are reminded to keep their computers secure and lock their screens when away from their desk.

#### Confirmation
1. Logout if login form not displayed.
2. Press _Login_ without entering user id or password and ensure login form is redisplayed with 'Invalid user/password' combination.
3. Repeat 2 with non-existent user.
4. Repeat 2 with invalid password.
5. Enter valid user id and password and ensure successful login.