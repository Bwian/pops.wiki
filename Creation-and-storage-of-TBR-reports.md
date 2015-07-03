#### Card
**As a [TBR administrator](./Actors-for-User-Stories) I want to create TBR reports so that phone and data usage can be monitored**

This user story is implemented under [this issue.](../issues/125)

Related User Stories:
* [Telstra Bill Reporting](../wiki/Telstra-Bill-Reporting)

#### Conversation
This requires a simple form to allow selection and upload of the Telstra billing.  Once uploaded, the file should be processed in the background using the [tbr gem](../../../tbr) functionality and the user redirected to a form which displays the latest TBR logfile.  This form should automatically refresh every few seconds to display new log entries.

The log display form should also be separately accessible and allow the viewing of logs from previous processing sessions. 

The root of the directory structure should be set from a configuration variable. tbr_root determines root directory for storing reports.  tbr_log determines directory for tbr.log.  Both default /tmp/tbr. 

#### Confirmation
Replace this text with descriptions of workflows for testing