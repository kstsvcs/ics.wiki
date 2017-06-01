# **OverView:**-
This module is for purchase and sales of items across departments. Roles involved here--

* ItemAdmin
* POSAdmin
* Admin

**But it works in two scenario:** 1. All Items of different department managed by ItemAdmin 2.Item managed by POSAdmin.
only POSAdmin is allowed to purchase or sales items for a department.
Itemadmin responsible for managing items(which item can be purchase or sale by a department). To purchase or sale items invoice needs to be created.
# **Roles :**
### ItemAdmin  -- 
This role is useful only if items of some departments managed by third person that is ItemAdmin. That means items are centralized across department ,individual department can not add new items or delete existing items. only ItemAdmin can add or delete items for those departments.Items of which department has to mange by ItemAdmin will be assigned by Admin.More about Admin role is provided at Admin role section.
Note: From system/coding(for programmer) point of view two types of role has to be assigned :i. IndividualRole -**ItemAdmin **ii. IcsRole/authority  - **POS_ROLE_ITEMADMIN**

### PosAdmin --

### Admin --

# **DataModel**
 __Data model for ItemAdmin__ - After login to the system 3 tabs(ItemManagement,Report,Configuration) will be available for 
 the user.
  1. ItemManageMent :+1: This will open a table regarding item information,button below that table are used to manage 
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
  2. Report :+1: 
  3. Configuration :+1: 

 
 **_DataModel for POSAdmin_** - On loging to system 4tabs(ItemManagement,PurchaseManagement,SalesManagement,Report,Configuration) will be available. 
  1. ItemManagement - This will open 4 table regarding item information,buttons below tables are used for some specific action.
       a) 1st table(Item List) :+1:  Item attribute details are as above.
       b) 2nd table(Item Vendor List) :+1:  it gives details about vendor of a specific item. 
       c) 3rd table(Item Taker List) :+1:  it gives information about the taker of a specific item
       d) 4th table(Item Loss List) :+1:  Information of loss details for an item
  2. PurchaseManagement - This will open 2 tables regarding invoice with item details for purchased items.
     a) 1st table(Purchase Invoice List) :+1:  It gives invoice details of purchasing items.Data model is as follows 
        * 
        *
        *
        *
        *
        *
        *
        *
        *
     b) 2nd table(Purchase Line Item(s)) :+1: It gives item details for a specific invoice.Data model is as follows
        *
        *
        *
        *
        *
        *
        *
        *
  3. SalesManagement - This will open 2 tables regarding invoice with item details for sales items.
     a) 1st table(Purchase Invoice List) :+1:  It gives invoice details of purchasing items.Data model is as follows 
        * 
        *
        *
        *
        *
        *
        *
        *
        *
     b) 2nd table(Purchase Line Item(s)) :It gives item details for a specific invoice.Data model is as follows
        *
        *
        *
        *
        *
        *
        *
        *
  4. Report - 
  5. Configuration - 

  # **Use Cases :**