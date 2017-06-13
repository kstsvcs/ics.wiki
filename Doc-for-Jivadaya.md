# JIVADAYA

## Purpose : 
Issuing books to the distributors, ordering required books to vendors, managing book master and challan management.

## Process : 
Jivadaya Admin running the department create a new order. Then issue this order with/without any book by creating a challan in DRAFT state.Later adding required books to that challan and make it prepare and issue those books to the distributor. At last settle that challan with receiving due payment.

## Roles : 
Roles involved in this module -- 1. JDADMIN(ROLE_JIVADAYA_ADMIN) 2. Jivadaya Clerk(ROLE_JIVADAYA_CLERK) 3. Jivadaya User(ROLE_JIVADAYA_USER)

## Data Model : 
 **Individual tab --** It shows Individual list table,data model of this table as follows 
 _Individual List table ::_
  * IcsId -(Long) Its a system generated unique id given to the Individuals when one be a part of ICS.
  * Legal Name -(String) Individual's real Name.
  * Initiated Name -(String) initiated name(if any) of an Individual
  * DoB -(Date) date of birth of an individual.
  * Address -(String) Address of an individual.
  * Phone -(String) Mobile No of an individual
  * Email -(String) Email id of an individual
  * Relationship - (Relationship) relation with family  or any individual.
  * Roles - (Role) role of the individual. eg. Collector,Guru,Counselor, counsellee,father,Mother etc
  * Status - (String) present status of an individual. eg. Active,Inactive.
  * Category -

**Book Master tab --** It shows 2 tables one is book details and other is stock detils,data model of these tables as follows.
 _Book List table ::_ 
  * Name -(String)
  * Author -
  * Publisher -
  * Category -
  * Type -
  * Language -
  * Alias -
  * Cost Price -
  * Sell Price
  * Stock -
  * Reorder Level -
  * Point -
  * Code -

_BookStock List table ::_
  * Stock date -
  * Quantity -
  * Price -

**Order Management tab --** It shows 2 tables one is order details and other is order item detils,data model of these tables as follows.
 _BookOrder List table ::_ 
  * Team -
  * Comments -
  * Order No -
  * Order Date -
  * Status -
  * Challan -
  * IcsId
  * PlacedBy
  
_Book Order Line Item(s) List table ::_ 
  * Name -
  * Quantity -

**Inward Entry tab --** It shows 2 tables one inward invoice and other is Invoice Line Item(s),data model of these tables as follows.
_Inward invoice table ::_ 
  * Invoice No -
  * Date -
  * Supplier - 
  * Invoice Amount -
  * Status -
  * Comments -
  * Due Date -
  * Payment Reference -
  
_Invoice Line Item(s) table ::_ 
  * Book Name -
  * Quantity -
  * Rate -

## Use Cases : 
  ### For role Jivadaya Admin : 
    On logging it gives 10 menus/tabs - 1. Individual 2.Book Master 3. Order Management 4. Inward Entry 5. Challan Management 6. Campaign Management 7. Scores 8. Reports 9. DashBoard 10. Search.

       
   1. Individual :+1: it shows all individuals of the logged in department. You can add new individual using 'create' button.

   2. Book Master :+1: It shows all books and their stocks,price etc. If there is multiple books entry for a particular book then you can merge all books to the original one by using 'Merge' button present bottom of the Book list table. You can also add,update,delete books using other buttons(+,/ etc) present there. To handle(add,update,delete) bottom table(BookStock List) first select a book from top table(Book List). Bulk upload of books is also possible , to know procedure check FAQs.

  3. Order Management :+1:  On clicking this tab it will show all order with book details for each order. First table(BookOrder List) shows all orders where as 2nd table(Book Order Line Item(s) List) shows books for a particular order. You can make a new order using button **'New'** _(click new -> enter distributor name,it will auto complete the form if distributor details present in the system, else fill all details except icsid)_, put a comments -> click Submit.
After issuing an order challan will be created.

Note : you can place new order with an existing unsettled challan, then you have to put refNo in the Unsettled Challan(refNo) box from the given unsettled challan list provided bottom of the dialog.The first section of a challan seperated by '/' is the ref No.
 
4. Inward Entry :+1:  it shows inward invoice and their books details.

5. Challan Management :+1: it shows challan list, Challan line items, Payments for challan, Expense for challan.
     * Challan List - this table shows all issued challan. You can prepare a challan if status is in 'Draft' state and  can settle if in 'Prepared' state. You can pay for a prepared challan up to challan amount in many installments.To add team members for a challan use team after selecting the challan. To cancel a challan select the challan then click cancel button.

     * Challan line items :+1: on select a challan it shows all items of that challan. You can add,update,delete items using buttons(+,/ etc) under this table.

     * Payments for challan :+1: on select a prepared/settled challan it shows all payments of that challan. You can add,update,delete payment details using buttons(+,/ etc) under this table.

     * Expense for challan :+1: on select a challan it shows all expense of that challan. You can add,update,delete expense details using buttons(+,/ etc) under this table.

6. Campaign Management :+1: 
7.Scores :+1: it gives report of distributed/sold books with score for the month. You can print score report for a particular day using print button present beside home button.
 
8. Reports :+1: You can download/see several report regarding challan,distributor,payment etc.

9. Dashboard :+1: 

10. Search :+1: 

### For role Jivadaya Clerk : Same as jivadaya admin, only some operation are not allowed here. eg. order , challan can not be deleted here..

### For role Jivadaya User :

## Important FAQs : 

Q. How to issue books by jivadaya Admin ?

Ans :+1:  First you need to crate an order. To create an order go to order management tab -> click new button present bottom of the Book order list table. enter distributor name, if distributor is already present then it will show distributors list, select the distributor,form will be auto completed. If not present then fill all the fields except icsid -> Submit. Now select the created order in the Book order list table and then click issue/quickissue ,a challan will be created either in Draft or Prepared status. You can add items(books) in the bottom table(Book Order Line Item(s) List),for that select the order then click add('+' present below Book Order Line Item(s) List table) -> fill book deatails ->save(present right side of '+' sign). You can also add books through Challan Management tab.

Q. How to prepare a challan ?

Ans :+1:  Go to Order management tab -> Select the order and click prepare. Only challan with status Draft can be prepared.

Q. What is the use of quickIssue and settle?

Ans :+1:  If you want to settle(if total amount paid) challan at the time of issue order

Q. How to pay for a challan ?

Ans :+1:  Go to challan Management tab -> select a challan -> click pay -> Fill payment details(For Cash bank details not required) -> Submit.

Q. Can I pay challan amount in more than one installment ?

Ans :+1:   Yes

Q. How to settle a challan ?

Ans :+1:  Go to challan management tab -> select the challan first -> click settle -> dialog will open -> enter payment detail for due amount if any, put returned book quantity if any then click once  out side of the current edit field -> click settle.

Q. How can I see all payment records for a challan.

Ans :+1:  Go to Challan management tab -> select the challan you want to see payment ref for -> Third table(Payments) from top will show all payment record for the selected challan.

Q. How to download book scores for a particular day ?

Ans :+1:  Go to scores tab -> click print -> choose a day ->click Ok.

Q. How to see Profit Report ?

Ans :+1:  Go to Report tab -> click Profit Report.

Q. How to see Payment Report Report ?

Ans :+1:  Go to Report tab -> click Payment Report Report.

Q. How to see Book Sold Report ?

Ans :+1:  Go to Report tab -> click Book Sold Report.

Q. How to see Daily Settlement Report  ?

Ans :+1:  Go to Report tab -> click Daily Settlement Report.

Q. How to see All Distributor Report ?

Ans :+1:  Go to Report tab -> click All Distributor Report.

Q. How to see Unsettled Challan Details Report ?

Ans :+1:  Go to Report tab -> click Unsettled Challan Details Report.

Q. How to upload book stock in bulk ?

Ans :+1:  Go to Book Master tab -> click choose file present bottom of the page -> select your file(.csv) with appropriate columns -> click upload.
check stock in the top table to see changes.

Q. How to find individual by his PAN ?
Ans :+1:  Go to Individual tab -> click search button present below the Individual table -> enter PAN No -> click search.

Q. How to order book in bulk for a particular distributor using file(.csv) ?
Ans :+1: Go to Order management tab -> enter icsid of the distributor and click choose file for 'upload book order in bulk' present bottom of the page -> select your file(.csv) with appropriate columns -> click upload. To get order file format download the excel file by clicking 'DownloadOrderTemplate' button present beside home button

Q. How to Upload challan settlement in bulk for a particular challanin using file(.csv) ?
Ans :+1: Go to Order management tab -> enter challan ref no and click choose file for 'Upload challan settlement in bulk' present bottom of the page -> select your file(.csv) with appropriate columns -> click upload.

Q.How to reject an book Order ?
Ans :+1:  Go to Order management tab -> select an order with status 'In-Progress' -> click reject. Only order with status Draft can be rejected.

Q. What happens if I quick issue an order ?

Ans :+1: It will directly create a challan with prepared status without going to challan management tab.

Q. What happens if I cancel a challan.
Ans :+1: Status of that challan will be cancelled and can not be used further, only Draft challan can be cancelled.

Q.