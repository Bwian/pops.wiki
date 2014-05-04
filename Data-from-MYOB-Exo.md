POPS relies on some data from the MYOB Exo SQL Server database, both to display things like supplier names and return invoice information to MYOB when the purchase order is finally processed.  There are at least three ways of doing this:

1. **Connecting directly to the MYOB database:** There are several problems with this: rails 4 does not currently support a SQL Server adapter so creating relationships across the two databases will require extra coding; performance is likely to be an issue, particularly when building dropdown lists of suppliers; and if the connection to the MYOB database is down, purchase orders cannot be created.
2. **Extracting and caching the data from the MYOB database on startup:** This removes the performance problem  and partially resolves the connection one but means a mechanism of refreshing the cache would be required.
3. **Storing the MYOB data in the POPS database:** This solves all the problems with option 1 but still requires a mechanism to refresh the MYOB-based tables in POPS. 

Option 3 is the preferred solution, at least until a [SQL Server adaptor](https://github.com/rails-sqlserver/activerecord-sqlserver-adapter) is implemented. Updating the POPS database can be fairly easily accomplished and initiated with an admin function when data needs to be refreshed.  Only the Supplier table is likely to need to be regularly updated.

Data from the following MYOB Exo tables will be needed.  Follow the links to the associated user stories for more details:
* **CR_ACCS** contains supplier information which is stored in the [Suppliers table](./Suppliers-Table).
* **BRANCHES** contains program codes and descriptions which are stored in the [Programs table](./Programs-Table).
* **GL_ACCS** contains general leger codes and descriptions which are stored in the [Accounts table](./Accounts-Table).
* **TAX_RATES** contains tax rate information which is stored in the [TaxRates table](./TaxRates-Table).
* **CREDIT_STATUSES** contains payment date information which is stored in the [CreditStatuses table](./CreditStatuses-Table)

New records can only be added by importing records from the MYOB tables. New records are set to status 'N' (new).  Existing records are not updated.  Updated records are set to status 'A' (active).  Records may be logically deleted by setting status to 'D' (deleted). (see [Refresh Lookup Tables](./Refresh-Lookup-Tables)) 
    