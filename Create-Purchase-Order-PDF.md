#### Card
**As any user I want to create a PDF version of the purchase order so that I can email or print it**

This user story is implemented under [this issue.](../issues/47)

#### Conversation
Purchase order examples can be found [here](../pops/blob/master/docs): [single page](https://github.com/Bwian/pops/blob/master/docs/PO-single.pdf?raw=true) and [multiple page](https://github.com/Bwian/pops/blob/master/docs/PO-multi.pdf?raw=true).

#### Questions
1. _I presume you don’t need Contract Number and would just include it in the item description if necessary?_ No. Include reference number instead
2. _Splitting out GST on each line is easy if you want to do it – just let me know._ Yes
3. _Do you need the facility to have a multi-line description as in the example?_ No.  30 character limit. 
4. _We’ve previously dispensed with quantity and unit price.  Do you want to reinstate them?  Usage could be optional._ No
5. _Should the contact person be the creator or the approver (or some generic person)?  Do you want an individual phone number and/or an email address?  (We currently store the email address but not the phone number.  Easy to add, though)_ creator and phone number
6. _Do we need to be able to handle multiple pages?  If so, what goes in the footer for the interim pages?_ probably not. Try it and see. 
7. _What do you want to do about delivery instructions?_. Multi-line delivery address in PO
8. _Do you want to get rid of the alternating background colours for the line items in my original example?_ Yes
9. _Colours or grey-scale?_ grey scale 

#### Confirmation
Testing covered in other user stories which make use of the PDF.