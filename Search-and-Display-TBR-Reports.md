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
       Cost Centres.pdf     one line per cost centre

The reports form displays dropdown lists to allow selection of:
* **the year and month** - default to most recent
* **user type** - populated depending on settings of users.tbr_admin and users.tbr_manager
* **service reports for selected month** - summary as the first line followed by detail reports.  If user type is TBR Administrator, the overall summary, cost centre summary, managers' summaries and all reports are included.  If the user type is TBR Manager, the summary for that manager and only associated reports are included.  

Email option is included in dropdown for TBR Administrator.  When selected, summary reports will be emailed to all managers and "unassigned" to TBR Administrator. 

Display selected PDF report (or email reports) when submit button pressed.

#### Confirmation
Replace this text with descriptions of workflows for testing