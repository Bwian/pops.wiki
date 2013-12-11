#### Card
**As a submitter I want to create and edit line items on an order**

This user story is implemented under [this issue.](../issues/32)

Related User Stories:
* [Create New Purchase Order](../wiki/Create-New-Purchase-Order)

#### Conversation
The line items form is opened from the [Purchase Orders](../wiki/Create-New-Purchase-Order) form and is used to create individual line items which are then displayed on the purchase order form.  See the [user story](../wiki/Create-New-Purchase-Order) for that form for information about accessing the line items form.
* Description [Text,40]: Description of line item. Can default to Account description.
* Program: BRANCHNO [Number,Long Integer]. From Exo list.
* Account: GLACCNO [Number,Long Integer]. From Exo list.
* TAXRATE_NO [Number,Long Integer]. From Exo list ie 10% GST, GST Free etc.
* Tax Total [Number,Double]: Calculated based on tax rate selection. From Exo but overrideable.

Prices are [entered tax inclusive](../issues/29) with GST calculated and displayed on the [Purchase Orders](../wiki/Create-New-Purchase-Order) form.

The default tax rate is determined by the following hierarchy.  (see also [this issue](../issues/30).)

1. Suppliers.tax_rate_id
2. Accounts.tax_rate_id
3. Default (32 - 10% NONCAP PURCH)

Program and account should default to last entered values.

The table creation script can be found in the [schema creation script](../blob/master/db/schema.rb) under _create table "items"_.

#### Confirmation
Replace this text with descriptions of workflows for testing