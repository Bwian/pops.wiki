#### Card
**As a [TBR User or Administrator](./Actors-for-User-Stories) I want access to TBR summary and detail reports so that Telstra services can be monitored and managed**

This user story is implemented under [this issue.](../issues/121)

Related User Stories:
* [Telstra Bill Reporting](./Telstra-Bill-Reporting)

#### Conversation
The [tbr gem](../../tbr) produces PDF reports in the following directory structure:

    +- YYYYMM               eg. July 2014 would be 201407
       +- summaries         summaries for each management group
       +- details           detailed report for each service
       Service Totals.pdf   one line per service

The reports form displays dropdown lists to allow selection of:
* **the year** - default to most recent
* **the month** - populated depending on the year, defaulting to most recent
* **service reports for selected month** - summary as the first line followed by detail reports.  If user is a TBR Administrator, the overall summary and all reports are included.  If the user is a TBR Manager, the summary for that manager and only associated reports are included.  Include email option in dropdown for TBR Administrator.  When selected, summary reports will be emailed to all managers and "unassigned" to TBR Administrator. 

Display selected PDF report when submit button pressed or perhaps when report dropdown changes.

#### Confirmation
Replace this text with descriptions of workflows for testing