#### [Top](#top)ics covered
[Purpose](#purpose)   
   
[Roles and Rights](#roles-and-rights)   
   
[Item Management](#item-management)   
--[Adding Items](#adding-items)   
--[Editing Items](#editing-items)   
--[Deleting Items](#deleting-items)   
--[Exporting Items](#exporting-items)   
--[Entering Location of Item](#entering-location-of-item)   
--[Merging Items](#merging-items)   
   
[Purchase Management](#purchase-management)   
--[Creating Purchase Invoice](#creating-purchase-invoice)   
----[1. Using the Purchase Entry button](#1-using-the-purchase-entry-button)   
------[Creating new invoice and adding items to it](#creating-new-invoice-and-adding-items-to-it)   
------[Adding items to an existing invoice](#adding-items-to-an-existing-invoice)   
----[2. Creating Invoice and line items separately using grid buttons](#2-creating-invoice-and-line-items-separately-using-grid-buttons)   
----[3. By bulk upload](#3-by-bulk-upload)   
--[Printing Invoice](#printing-invoice)   
--[Preparing Invoice](#preparing-invoice)   
--[Entering Payment details](#entering-payment-details)   
--[Sending the Invoice](#sending-the-invoice)   
--[Holding the Invoice](#holding-the-invoice)   
--[Submitting the Invoice](#submitting-the-invoice)   
--[Settling the Invoice](#settling-the-invoice)   
   
[Sales Management](#sales-management)   
--[Creating Sales Invoice](#creating-sales-invoice)   
--[Printing Sales Invoice](#printing-sales-invoice)   
--[Update Amount](#update-amount)   
--[Preparing the Sales Invoice](#preparing-the-sales-invoice)   
   
[Configuration](#configuration)   
   
[Data Model](#data-model)   
***
## [Purpose](#purpose) 
Purchase and sales of items across departments   
    <div align="right"> [Top&uarr;](#topics-covered) </div>   
***
## [Roles and Rights](#roles-and-rights)   
Roles involved are:   
* ItemAdmin: Can add or delete items across departments. Admin assigns which department's items can be added/deleted by ItemAdmin.   
* POSAdmin: Can purchase and sell items across departments. POSAdmin can manage(add,update,delete) items if the running department is not managed by ItemAdmin, but rate and stock can be updated in any condition. Download some report and configure some setting(eg. whether overhead percentage is applicable or not) for items is also allowed to POSAdmin.
* Admin: Can map POSadmin departments to a specific ItemAdmin. Login with ROLE_ADMIN -> goto URL  http://localhost:8080/ics/helper/configItemDeptMapping ->It will open a grid for mapping departments.   
    [Top&uarr;](#topics-covered)   
***
## [Item Management](#item-management)
A person with the role POSItemAdmin can add/delete items. POSAdmin can add/delete items only if items are not managed by POSItemAdmin for his department (i.e. if POSItemAdmin is not configured for his department).   
   
### [Adding Items](#adding-items)
Items can be added in two ways:
1. **Using Add button**: Login with POSItemAdmin role. Click on add(+) button -> then enter Name, Category, Brand, OtherNames, Description, Rate -> click save button. Among attributes, Name is mandatory others are optional. This action will add the same item to other departments which are assigned to this POSItemAdmin by Admin.

2. **Through Bulk Upload**: Create a file(.csv) with columns Name, Category, Brand, Othernames, Description, Rate. Now click on choose file(present below the item list table) -> select your file(.csv) -> click upload.

### [Editing Items](#editing-items)
Some specific attributes (Name, Category, Brand, Othernames, Description, Rate) can be updated by POSItemAdmin. To update a item first select an item/row from the grid Item List -> click edit(pen like right side of + sign) button -> make your changes -> click save. This changes will reflect to the same item of other departments which are managed by the POSItemAdmin.

### [Deleting Items](#deleting-items)
Select an item. Click delete(left bottom corner of item list table with a dustbin icon) button. This will delete the same item of other departments which are managed by POSItemAdmin.

### [Exporting Items](#exporting-items) 
Click on Export button below the Item List grid. It will download a .rar file extracting which you will get the excel sheet.

### [Entering Location of Item](#entering-location-of-item)
Selecting an item and clicking the Location button below the Item List grid allows to enter the location details of the item.

### [Merging Items](#merging-items)
Selecting more than one item and clicking on the Merge button below the Item List grid opens the Merge Items dialog. Entering the details on the dialog and clicking Ok merges the items.   
    [Top&uarr;](#topics-covered)   
***
## [Purchase Management](#purchase-management)   
### [Creating Purchase Invoice](#creating-purchase-invoice)
There are three ways to create Purchase Invoice:
#### [1. Using the Purchase Entry button](#1-using-the-purchase-entry-button) 
This will create invoice and invoice item at once. Either you can create new invoice or add item in an existing invoice with status Draft.

##### [Creating new invoice and adding items to it](#creating-new-invoice-and-adding-items-to-it)
To create a new invoice click on purchaseEntry button without selecting any rows of Purchase Invoice List table. It will open a dialog with following options in two sections -- To, Department, Item, Unit, TotalWithoutTax, TaxRate, Quantity.

To - Raised for which person. Enter name of that person.

Department - Issued by which department. Choose department from dropdown.

Item - Enter a few letters of an item it will so related items. Select one, on selecting it will show details in the bottom table.

Unit - Select unit.

TotalWithoutTax - Enter total amount without calculating tax. Immediate change will occur to the rate and totalPerItem of the bottom table. This field is mandatory.

Taxrate - if applicable put taxRate. Immediate change will occur to the rate and totalPerItem of the bottom table. eg. for 5% taxRate enter 5.

Quantity - Give quantity of the item. Immediate change will occur to the rate and totalPerItem of the bottom table. Press enter to add this item to the bottom table row.
   
##### [Adding items to an existing invoice](#adding-items-to-an-existing-invoice)
This will work only if the existing invoice is in DRAFT mode. To add invoice items in an existing invoice, first select an invoice from Purchase Invoice List grid and click Purchase Entry button. It will open a dialog same as creating new invoice above with existing invoice details (Invoice No, Invoice Date). Rest of the process is same as above used for creating new invoice. __Please note that if you add an item that is already present in the existing invoice, then Rate, TotalAmount etc. will be calculated based on newly added item details and qty will be increased.__

**Note :** You can modify Rate and OrderQty at bottom table cell. Item will be added to the table only when you press enter key keeping cursor at OrderQty or Quantity text box after filling all item details. You can also add item using 'Add More' button in the bottom table.

#### [2. Creating Invoice and line items separately using grid buttons](#2-creating-invoice-and-line-items-separately-using-grid-buttons) 

First you need to create an invoice using buttons in the Purchase Invoice List grid then add item to that invoice using buttons in the Purchase Line Item(s). Item can be added to the invoice till the status of invoice remains 'DRAFT'.

Steps to follow to create invoice - Click on add(+) button present at the bottom of the 'Purchase Invoice List' grid -> then populate editable fields-> click save(square button appear after click add(+) button). To know meaning the attributes/columns see the data model section below. After completing above steps, select the created invoice and go through the following steps to add line item to that invoice - click on add(+) button present in the 'Purchase Line Item(s)' grid -> then enter ItemName (item should be present for that department, if not it will create new item if permission granted for that department. To know how to add item to a department please refer to [Item Management](#item-management) section of this document) and other details -> click save (square button appear after click add(+) button). To know meaning of the attributes/columns go to data model section for this table.

**Note ** : Amount for line items will be calculated depending on provided input details - if TotalWithoutTax and TaxRate are provided then after adding tax to that total TotalWithTax and Rate will be calculated. Else if tTotalWithTax and TaxRate is provided then after deducting tax from that total TotalWithoutTax and Rate will be calculated. Else if only Rate is provided then TotalwithTax will be calculated as Quantity*Rate.   

#### [3. By bulk upload](#3-by-bulk-upload)
Invoice can be created using the Choose File button to select the file in the format given and clicking the Upload button.

### [Printing Invoice](#printing-invoice)
Select an invoice and click the Prn button at the bottom of the Purchase Invoice List grid.

### [Preparing Invoice](#preparing-invoice)
Selecting and invoice in DRAFT state and clicking the Prep button at the bottom of the Purchase Invoice List grid will make the status of the invoice as PREPARED.

### [Entering Payment details](#entering-payment-details)
Selecting an invoice and clicking the Pay button at the bottom of the Purchase Invoice List grid will open the Payment Reference dialog through which the payment details can be entered.

### [Sending the Invoice](#sending-the-invoice)
Selecting a PREPARED purchase invoice and clicking the Send button at the bottom of the Purchase Invoice List grid will make the status of invoice as SENT and a Sales invoice in DRAFT state will be created corresponding to this purchase invoice i.e. all items of the invoice are directly sent to other department for sale. The sales invoice then can be edited to change the department etc.   

### [Holding the Invoice](#holding-the-invoice)
The invoice can be set into HOLD state by clicking the Hld button at the bottom of the Purchase Invoice List grid if there are some issues with the vendor or the purchased items.   

### [Submitting the Invoice](#submitting-the-invoice)
Invoice in PREPARED state can be submitted to EMS by clicking the Sub button at the bottom of the Purchase Invoice List grid and entering details in the dialog opened and Submited. The EAR gets auto approved and ERR gets submitted. 

### [Settling the Invoice](#settling-the-invoice)
Invoice can be settled against advance cash by clicking on the Sttl button at the bottom of the Purchase Invoice List grid and entering details in the dialog opened.   
    [Top&uarr;](#topics-covered)   
***
## [Sales Management](#sales-management)   
### [Creating Sales Invoice](#creating-sales-invoice)
Sales Invoice can be created in three ways similar to Purchase invoice. Please refer to [Creating Purchase Invoice](#creating-purchase-invoice).   

### [Printing Sales Invoice](#printing-sales-invoice)
Select an invoice and click the Print button at the bottom of the Sales Invoice List grid.   

### [Update Amount](#update-amount)
Extra Amount and Discount Amount can be updated by clicking on the UpdateAmount button at the bottom of the Sales Invoice List grid and entering the details in the dialog opened.

### [Preparing the Sales Invoice](#preparing-the-sales-invoice) 
Selecting and invoice in DRAFT state and clicking the Prep button at the bottom of the Sales Invoice List grid will make the status of the invoice as PREPARED.   
    [Top&uarr;](#topics-covered)   
***
## [Configuration](#configuration) 
Entering overhead percentage and clicking Update will increase the price for sales by the percentage entered.    
    [Top&uarr;](#topics-covered)   
***

## [Data Model](#data-model)   
 __Data model for ItemAdmin__ - After login to the system 3 tabs(ItemManagement,Report,Configuration) will be available for the user.
  1. ItemManageMent : This will open a table regarding item information,button below that table are used to manage 
   items(add,update,delete).Item attribute(column details) given below.
    Table Name(Item List)--
    * Name - This is the item name consist of letter or digit, beginning with a letter 
    * Category - Item category eg. fruit,vegetables etc
    * Brand - Item brand eg.
    * OtherName - other names of the above item name.
    * Description - Description of that item. Mainly what for it is used. 
    * Rate - Rate of the item. it supports float,decimal values
    * Stock - Stock of the item. (Handled by POSAdmin only). it supports float,decimal values.
    * Worth - Total Price of the stock item(Automatically calculated if stock and rate is provided)
    * ExpiryDate - Expiry date of the item eg. 12-12-2017(there will be a calendar/date picker to choose date )
    * Location - Where the item is kept in the store
    * Threshold - Number(stock value) below which item needs to be reordered.(it supports folat,decimal values)
  2. Report : 
  3. Configuration : 

 
 **_DataModel for POSAdmin_** - On loging to system 4 tabs(ItemManagement,PurchaseManagement,SalesManagement,Report,Configuration) will be available. 

  1. ItemManagement - This will open 4 table regarding item information,buttons below tables are used for some specific action.

       a) 1st table(Item List) :  Item attribute details are as above.

       b) 2nd table(Item Vendor List) :  it gives details about vendor of a specific item. Column details are as follows.

        * Vendor : Vendor Name(It accepts string) eg. Gopal Stores
        * Purchasedate : Date of purchase eg. 12-12-2017 ,you can choose date from  datepicker
        * InvoiceNo :+1 Its a invoice No(It accepts string,it is autogenerated if not provided)
        * Qty : Item quantity (accepts float or integer) eg. 5, 6.2 etc
        * Unit : Unit of the item. eg. KG,ML etc
        * Rate : Rate of the item(accepts float) eg. 22.25
        * Description : Description about the item.(accepts string)


       c) 3rd table(Item Taker List) :  it gives information about the taker of a specific item.Column details are as follows.

        * Taker : Individual Name who purchase item (accepts String,After creating purchase invoice shows here)
        * DateTaken : Date of purchasing. eg.12-12-2017
        * InvoiceNo : Invoice of the selected item (String)
        * Qty :  item quantity( accepts float/double)
        * Unit : unit of the item. eg. KG,L etc
        * Rate : rate of the item eg. 22.50
        * Description : item description
        

       d) 4th table(Item Loss List) :  Information of loss details for an item.Column details are as follows.

        * Item : name of the Item(String)
        * Quantity : quantity of the item(Double)
        * Unit : unit of the item eg. KG,PACKET etc
        * Rate : rate of the item eg. 12.75(Double/Big Decimal)
        * Total : total loss Amount (Double)
        * Location : Place of the item(String)
        * LossDate : Date
        * Comments : comments about the reason of loss/ others

  2. PurchaseManagement - This will open 2 tables regarding invoice with item details for purchased items.

     a) 1st table(Purchase Invoice List) :  It gives invoice details of purchasing items.Data model is as follows 
        * InvoiceNo : Invoice No(String).If not provided will auto generate
        * Date : Purchase date .eg. 12-12-2017(using date picker you can choose date)
        * Vendor :  Vendor name(String)
        * ItemTotal : float data type
        * Extra : if there is any extra amount(float data type).
        * Discount : if there is any discount(float data type).
        * InvoiceAmount : will auto calculate(float data type)
        * Department : Department name(String)
        * Comments : data type string
        * Mode : Payment Mode(String) eg. CASH,NEFT,RTGS etc
        * PaymentReference : auto generated(data type string)
        * Status : invoice status(String). eg. DRAFT,PREPARED,CANCELLED etc

     b) 2nd table(Purchase Line Item(s)) : It gives item details for a specific invoice.Data model is as follows
        * ItemName : Item name(string)
        * Qty : item quantity(Big Dwcimal)
        * Unit : Item unit(String) eg. KG,L,ML etc
        * TotalWithoutTax : total item amount without tax.(Big Decimal)
        * TaxRate : Tax rate per item(Big Decimal)
        * Rate : Rate per item(Big Decimal)
        * TotalWithTax : Total item amount with tax(Big Decimal)
        * Description : about item(String)

  3. SalesManagement - This will open 2 tables regarding invoice with item details for sales items.
     
     a) 1st table(Sales Invoice List) :  It gives invoice details of selling items.Data model is as follows 
        
        * Number : Invoice No(String)
        * Date : selling date(date) eg. 12-12-2017
        * To : person to whom items sold(String)
        * ToDepartment : Raised for which department(Department)
        * ItemTotal : total amount without tax (New Bigdecimal)
        * Extra : if applicable (New Bigdecimal)
        * Discount : if applicable (New Bigdecimal)
        * Amount : total amount with tax. (New Bigdecimal)
        * Comments : about selling details(String)

     b) 2nd table(Sales Line Item(s)) :It gives item details for a specific invoice.Data model is as follows
        
        * ItemName : Name of the Item. (String)
        * Qty : Quantity of item. (New Bigdecimal)
        * Unit : Item unit. eg. KG,L,PACKET
        * TotalWithoutTax 1: total amount without tax with overhead added if applicable.(New Bigdecimal)
        * TaxRate : tax rate. (New Bigdecimal)
        * Rate : rate per item (New Bigdecimal)
        * TotalWithTax : total amount with tax with overhead added if applicable.(New Bigdecimal)
        * Description : about item details

  4. Report - POSAdmin has access to the folling reports
* Price List
* Vendor Report
* Sales Report
* Consumption Report
* Item Purchase Report
* Item Sale Report
* Item Sale Consolidated Report
* Item Purchase-Sale Report
* Payment Report
* Generate Purchase List
* Purchase Sales Total Amount

  5. Configuration - Configure  overhead percentage : if value is >0 then overhead will be applied to a sales item,if 0 then not applicable.
    [Top&uarr;](#topics-covered)   
***
