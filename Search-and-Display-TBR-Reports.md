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

TBR users should have access to current and previous summaries and detailed reports as follows:
* Administrator should have access to the overall summary and all detailed reports.
* Users (usually program managers) should have access to summary and detail reports for services for which they are responsible.

All users should be presented with a list of available directories and the reports available to them.  These reports should be viewable and printable within the browser.

#### Confirmation
Replace this text with descriptions of workflows for testing