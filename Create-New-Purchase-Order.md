#### Card
**As a creator I want to create new purchase orders**

This user story is implemented under two issues:

* [Create New Purchase Order Header](../issues/27)
* [Create New Purchase Order](../issues/7)

#### Conversation
The purchase order consists of the following information:
##### Header
* Invoice Date: TRANSDATE [Date/Time]. Can be blank for order. May need separate PODATE
* Payment Due: DUEDATE [Date/Time]. Default calculated from Exo Supplier file plus invoice date
* Supplier: ACCNO [Number,Long Integer]. From Exo list of suppliers
* Supplier Name: NAME [Text,30]. Usually imported from Exo based on supplier account. May need to override and use a Miscellaneous Account Number if staff can not find the Supplier in the list.
* Invoice No: INVNO [Text,20]. Can be blank for order. Required for processing.
* Reference: REF1 [Text,20]. Optional. Used for additional invoice references.
* Order No: ORDERNO. Auto generated - no override
* Creation date
* Creator
* Approver
* Approval date
* Processor
* Process date

The table creation script can be found in the [schema creation script](../blob/master/db/schema.rb) under _create table "orders"_.
##### Line item
* Program: BRANCHNO [Number,Long Integer]. From Exo list.
* Account: GLACCNO [Number,Long Integer]. From Exo list.
* Description [Text,40]: Description of line item. Can default to Account description.
* Quantity [Number,Double]: Optional, may save space to ignore this and treat as 1.
* Unit Price [Number,Double]: Optional, may save space to ignore this and make same as Total.
* Subtotal [Number,Double]: Ex GST line amount.
* Tax Total [Number,Double]: Calculated based on tax rate selection. From Exo but overrideable.
* TAXRATE_NO [Number,Long Integer]. From Exo list ie 10% GST, GST Free etc.

Once entered, the information can be saved as a Draft or Submitted for approval.
 
#### Questions
1. _What information is required to create a new PO?  Please supply field names and datatypes for header and line items in the Conversation section_  See above
2. _What fields will be filled with information from Exo?_  See above
3. _For each field, is the key or description information (or both) stored for later transfer to Exo?_  All fields above will be stored for transfer to Exo. I have left out other fields that Exo may require but which can be worked out from this information.
4. _Does the information looked up from Exo change frequently?  (if it doesn't change often then caching the lookup info might be a better option than reading it on the fly)_  It doesn't change very often but it may need an option if the Accounts Officer notices that a new supplier is needed and adds it to Exo to refresh the cache.
5. _What do we do if some information is not already stored in Exo? (e.g. new supplier)_  Next to the ACCNO field we may need a "New Supplier" button which will default to #0 Miscellaneous Supplier and leave the Account Name field blank. The Accounts Officer will then need to decide whether to add a new supplier or leave as Miscellanous for a one-off payment.
6. _Is the Accounts Officer allowed to create Purchase Orders?_  The Accounts Officer is allowed to create Purchase Orders ie for personal reimbursement and will need a manager to authorise before being able to process for payment.
7. _To avoid confusion with the lineitem account, can we change Account in the header to Supplier?_  Yes
8. _Where does TAXRATE-NO come from?_ dbo-TAX-RATES table emailed
9. _Is the unit price ex-GST?_ 
10. _Do you really need to display the sub-total?_
11. _Is the tax rate displayed as TAX-RATES.RATE or SHORTNAME?_
12. _I'm thinking that we probably shouldn't store the sub-total or total but just calculate from quantity x unit price x GST?_

#### Confirmation
Replace this text with descriptions of workflows for testing