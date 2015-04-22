#### Card
**As a [TBR Administrator](./Actors-for-User-Stories) I want to store information about Telstra services so that reports can map services to users and managers**

Related User Stories:
* [Telstra Bill Reporting](./Telstra-Bill-Reporting)

#### Conversation
This requires a new table (tbr_services) with the usual maintenance form and the following columns:
* **manager_id** - User.id of the manager responsible for this service
* **user_id** - User.id of the user of the service
* **code** - the telephone number or service identifier
* **name** - a description of the service including location and/or owner
* **cost_centre** - cost centre code (optional)
* **rental** - service rental information
* **service_type** - the type of service.  Possibly a combo-list populated by previously entered services
* **comment** - any other information

The maintenance form should only be accessible by a [TBR Administrator](./Actors-for-User-Stories).

#### Confirmation
Replace this text with descriptions of workflows for testing