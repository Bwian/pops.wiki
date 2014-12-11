#### Card
**As an administrator I want to use Microsoft Active Directory for authenticating users so that users do not need to separately log in to POPS**

This user story is implemented under [this issue](../issues/40) and [this one.](../issues/98)

Related User Stories:
* [Authentication](../wiki/Authentication)

#### Conversation
Microsoft Active Directory should be used to authenticate users with authorisation provided against the POPS _users_ table.  Use of MAD is controlled by environment variable (config/application.yml) so that login can still be done in development environment.  A generic MAD user needs to be established to allow an initial search to be done on the user name.  The DN string returned by the search is then used as the user for the actual authentication. Errors returned by the authentication process should be passed back to the login form unless an Invalid Credentials error (49) is returned.

When an authenticated user logs in for the first time, a _users_ record is created using relevant information from the MAD entry with the ability only to create purchase orders.  The first user should also be flagged as an admin user.  The default approver should be set the first time the new user creates a purchase order.  