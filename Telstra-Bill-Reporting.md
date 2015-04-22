The Telstra Billing Report (TBR) functionality facilitates parsing of monthly billing files produced in accordance with Telstra On Line Billing Service technical specfications, producing detailed and summary billing reports in PDF format.  This functionality was originally developed for [Windows using GTK libraries](https://github.com/Bwian/tbr_gtk), but the business logic has now been encapsulated in the [tbr gem](https://github.com/Bwian/tbr).  This sub-project of POPS wraps the tbr gem functionality in a rails UI.

There are three main functional areas:
* [Creation and storage of reports](./Creation-and-storage-of-TBR-reports) - uses the tbr gem to parse the files and create PDF reports
* [Search and display reports](./Search-and-Display-TBR-Reports) - allows browser access to previously created reports
* [Maintain service information](./Maintain-TBR-service-information) - maintains a database of information about the telephone services

Access restrictions are documented in the [TBR Authorisation](./TBR-Authorisation) story.