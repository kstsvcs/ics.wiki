Description : To keep record of all the items used in the service of temple devotees.  

Roles : ROLE_VS_ADMIN, ROLE_VS_USER

Data Model : 
Database involved --> Invoice, InvoiceLineItem.
invoice with line items will be create  whenever items are issued to a devotee.
Items need to be loaded for the department before issuing the items.

Use Cases : 
Step 1 : To add items go to item/vsUserItems.
Step 2 : To issue items go to item/vsIssueVsItem  --> Enter icsid(to whom items are issued)/you can directly choose a person searching  by name,mobile or emails using the button icon present there ,press enter key after input for search) --> individual details will be shown to the right side as consumer deails.--> now enter item code and press enter key to add different items to be issued(each time u press enter key for the same item code it will increase the qty until the stock is full)--> u can also increase/decrease qty using +,- button of the order items - > Click Place order.

** To delete an item to be issued click the delete button present right side of the order items

** To reset Order items and start for a new  click reset button.