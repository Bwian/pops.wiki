#### Card
**As a [TBR administrator](./Actors-for-User-Stories) I want to create TBR reports so that phone and data usage can be monitored**

Related User Stories:
* [Telstra Bill Reporting](../wiki/Telstra-Bill-Reporting)

#### Conversation
This requires a simple form to allow selection and upload of the Telstra billing.  Once uploaded, the file should be processed in the background using the [tbr gem](../../../tbr) functionality and the user redirected to a form which displays the latest TBR logfile.  This form should automatically refresh every few seconds to display new log entries. 

#### Confirmation
Replace this text with descriptions of workflows for testing