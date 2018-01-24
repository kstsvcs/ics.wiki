#### [Top](#top)ics covered   
[Purpose](#purpose)   
[Process](#process)   
[Roles](#roles)   
[Jivadaya Configuration](#jivadaya-configuration)   
[CRUD on Book Stock](#crud-on-book-stock)   
[Placing Order for Book Distributor](#placing-order-for-book-distributor)   
[Rejecting a book order](#rejecting-a-book-order)   
[Issuing Book Order](#issuing-book-order)   
[Preparing the Challan](#preparing-the-challan)   
[Cancelling a Challan](#cancelling-a-challan)   
[Printing a Challan](#printing-a-challan)   
[Print Bill](#print-bill)   
[Making Payment for the Challan](#making-payment-for-the-challan)   
[Submitting donations by book distributor and using the donations to pay for challans](#submitting-donations-by-book-distributor-and-using-the-donations-to-pay-for-challans)      
[Settling a Challan](#settling-a-challan)   
[Entering Team Member names for book distribution](#entering-team-member-names-for-book-distribution)   
[Sending Challan to other Department](#sending-challan-to-other-department)   
[Making entries of invoice of books bought from supplier and books returned by book distributor](#making-entries-of-invoice-of-books-bought-from-supplier-and-books-returned-by-book-distributor)   
[Creating New Supplier](#creating-new-supplier)   
[Exchanging Books by Distributor](#exchanging-books-by-distributor)   
[Auto Followup](#auto-followup)   
[Campaign Management](#campaign-management)   
[Book Distribution Scores Announcement Process](#book-distribution-scores-announcement-process)   
[Data Model](#data-model)
***
## [Purpose](#purpose) 
To enable book distribution and capture details.  
[Top&uarr;](#top)   
***
## [Process](#process) 
Book distributor goes to the Jivadaya department to get books for distribution. Jivadaya Admin/Clerk running the department creates a new book order. He/she then issues this order with/without any line items. A challan is created in DRAFT state or PREPARED state if the order is quickIssued. Line items are added to the challan if required and the challan is prepared if it is in DRAFT state. The books are issued to the distributor. The book distributor makes payment all together or part by part until the challan is settled.   
[Top&uarr;](#top)   
***
## [Roles](#roles) 
Roles involved in this module:   
1. Jivadaya Admin   
2. Jivadaya Clerk    
3. Jivadaya User   
[Top&uarr;](#top)   
***
## [Jivadaya Configuration](#jivadaya-configuration)
1. Setup the application (https://github.com/kstsvcs/ics/wiki/Application-Setup).    
2. Go to IcsUser and create an individual.   
3. Go to role/gridlist page and assign the role JDADMIN to the created individual.   
4. Go to IcsUser and create an individual with legal name 'Jivadaya Collection'.   
5. Go to Language and create some languages with category='Jivadaya' and type='Book'.   
6. Login with the loginid of the individual to whom JDADMIN role is assigned.   
Follow the configuration steps from the document for Donation Module:   
Creating Cost Category and Cost Center   
Creating Scheme   
Configuration   
Also create a department with the same name as the created cost center for Jivadaya.   
[Top&uarr;](#top)   
***
## [CRUD on Book Stock](#crud-on-book-stock)
CRUD can be done on Books and book stock through the Book Master tab.   
Book stock can also be uploaded in bulk.   
[Top&uarr;](#top)   
***
## [Placing Order for Book Distributor](#placing-order-for-book-distributor)
1. Go to Order Management.   
2. Click on the 'New' button below the BookOrder List grid.   
3. Enter the book distributor details in the New Order dialog opened and click on Submit button.   
4. The new order created will be displayed in the BookOrder List grid with status = 'Submitted'.   
5. Select the new order created in the BookOrder List grid and click on the '+' button below the Book Order Line Item(s) grid.   
6. Enter the Name and Quantity of books for order and click on save. In the same way, create as many line items as required for the order.   
Alternatively, book order can be uploaded using a csv file with the columns Name, Language, Type, SellingPrice, IssueQuantity, ReturnQuantity. On uploading the csv file, a new order will be created with status = 'Submitted' and the rows in the csv file as line items.   
[Top&uarr;](#top)   
***
## [Rejecting a book order](#rejecting-a-book-order)
Select a book order in the BookOrder List grid and click on the Reject button below the grid. Only the book orders with status 'Submitted' or 'In-Progress' can be rejected.   
[Top&uarr;](#top)   
***
## [Issuing Book Order](#issuing-book-order)
Select the order created in the BookOrder List grid and click on the 'Issue' button below the BookOrder List grid. 
Issuing the order creates a challan (outward) with status = 'DRAFT' for the order. The status of the order will be changed to 'Fulfilled'. QuickIssue will create a challan with status = 'PREPARED'. QuickIssueAndSettle will create a challan with status = 'PREPARED' and settle the payment. Process will set the status to 'In-Progress'. The outward challan can be viewed from the Challan Management page.   
[Top&uarr;](#top)   
***
## [Preparing the Challan](#preparing-the-challan)
Click on the Prepare button below the Inward Invoice List grid / Challan List grid to change the status of the challan from 'DRAFT' to 'PREPARED'.   
[Top&uarr;](#top)   
***
## [Cancelling a Challan](#cancelling-a-challan)
Selecting a challan in the Challan List grid and clicking on Cancel button below the grid will set the status of the challan to 'CANCELLED'. The challan cannot be used further. Only challans with status = 'DRAFT' can be cancelled.   
[Top&uarr;](#top)   
***
## [Printing a Challan](#printing-a-challan)
Selecting a challan in the Challan List grid and clicking on Print button below the grid will open the Print Challan dialog. Clicking the Print button on this dialog will print the challan.   
[Top&uarr;](#top)   
***
## [Print Bill](#print-bill)
1. Selecting a challan in the Challan List grid and clicking on PrintBill button below the grid will open the Bill Details dialog. 
2. Enter the details on the dialog and click ok.   
3. Bill of Supply dialog will be displayed. Clicking on the Print button on this dialog will print the bill.      
[Top&uarr;](#top)   
***
## [Making Payment for the Challan](#making-payment-for-the-challan)
1. Selecting a challan in the Inward Invoice List grid / Challan List grid and click on the Pay button below the grid.   
2. Enter the details on the dialog opened and click on Submit button.   
Payment of challan amount can be done in more than one installment. For an outward challan, selecting a challan in the Challan List grid will display all the payment records for the challan. If payment is done part by part, then once the full amount is paid, the user has to explicitly settle the challan by selecting the challan and clicking on the 'Settle' button below the grid and clicking on 'SettleAndClose' button.   
[Top&uarr;](#top)   
***
## [Submitting donations by book distributor and using the donations to pay for challans](#submitting-donations-by-book-distributor-and-using-the-donations-to-pay-for-challans)
AckPay feature comes into picture when a book distributor gets donations and submits them to the Jivadaya department. The donations brought in by the book distributor can be further used to settle the challans of the book distributor.   
1. Select a challan for the book distributor who has brought the donation in the Challan List grid on Challan Management page and click on the AckPay button below the grid.    
2. Enter the donation details on the AckPayment dialog opened and click Submit. Entry for the Ack Payment with auto generated RBNO/RNO will be displayed in the ACK Payment grid when the challan is selected in the Challan List grid.   
3. To make payment for a challan for the book distributor, select the challan in the Challan List grid and click on Pay button below the grid.   
4. On the Payment Reference dialog opened, select Payment Mode as 'AgainstDonation', enter the amount and enter the RBNO/RNO of the ACK Payment in the Instrument No field and click Submit.   
The amount will be deducted from the Ack Payment and will be displayed in the 'Consumed' column and the available balance will be displayed in the 'Available' column. The payment of the amount will be done for the challan.   
[Top&uarr;](#top)   
***
## [Settling a Challan](#settling-a-challan)
1. Select a challan in the Challan List grid on Challan Management page and click on the Settle button below the grid.   
2. Enter the details in the dialog opened and click on 'ReturnOnly' if only books are to be returned and no payment is to be made, or 'SettleAndClose' if all the issued books are distributed and the payment for it is to be settled, or 'SettleAndCarryForward' if payment for distributed books is to be settled and new challan is to be made for the books not distributed.   
[Top&uarr;](#top)   
***
## [Entering Team Member names for book distribution](#entering-team-member-names-for-book-distribution)
1. Select a challan in the Challan List grid on Challan Management page and click on the Team button below the grid.   
2. Enter comma separated names of team members for book distribution for the selected challan and click on Submit button.   
3. Team member names will appear on the gridlist and also the print dialog for the BookScore report.   
_Team member names can also be added when the challan status is DRAFT or PREPARED or SETTLED_   
[Top&uarr;](#top)   
***
## [Sending Challan to other Department](#sending-challan-to-other-department)
This functionality is useful for enabling another department to manage their own stock. The outward challan is sent to the department which becomes the inward challan for that department.
1. Create an individual with name as that of the department to which challan is to be sent (Part of system configuration).
2. From role/gridlist page, grant the role JivaDayaDepartment to the individual created and department as the department of the Jivadaya Admin.
3. Create a book order with distributor name = individual created above. Add line items to the order and issue the order. Outward challan will be created.
4. Select a challan and click on the Send button below the Challan List grid on the challan management tab.   
5. An invoice is created with status = 'DRAFT'.   
[Top&uarr;](#top)   
***
## [Making entries of invoice of books bought from supplier and books returned by book distributor](#making-entries-of-the-invoice-of-books-bought-from-supplier-and-books-returned-by-book-distributor)
1. Go to Inward Entry page.
2. Click on the '+' button below the Inward Invoice List grid. Enter data in the fields and click on save button. An Inward Invoice will be created and displayed in the Inward Invoice List grid.   
3. Select the invoice in the Inward Invoice List grid and click on the '+' button below the Challan Line Item(s) grid.
4. Enter book name, quantity and rate and click on save button. In the same way, create as many line items as required for the invoice. Alternatively, line items can be uploaded in bulk by uploading a csv file with columns 'BookName', 'Qty', 'Rate'.    
[Top&uarr;](#top)   
***
## [Creating New Supplier](#creating-new-supplier)
When the NewSupplier button below Inward Invoice List in Inward Entry is clicked, the details are taken and new supplier is created with the role 'JivadayaSupplier'. Category of the role is 'System'.   
[Top&uarr;](#top)   
***
## [Exchanging Books by Distributor](#exchanging-books-by-distributor)
When Exchange button below the Inward Invoice List in Inward Entry is clicked, distributor details are taken and a new invoice is created with status = 'DRAFT'. The user can then select the invoice and add line items for the books returned. When the invoice is prepared (status = 'PREPARED'), the stock is increased.    
[Top&uarr;](#top)   
***
## [Auto Followup](#auto-followup)   
If challan is not settled within 20 days, an email and sms is sent to the distributor.   
If challan is not settled within 30 days, an email and sms is sent to the counsellor of the distributor.   
If challan is not settled within 40 days, an email and sms is sent to the Jivadaya admins.   
[Top&uarr;](#top)   
***
## [Campaign Management](#campaign-management)   
CRU(D?) operations for campaign can be done from the Campaign Management tab.   
1. Create a campaign.   
2. To add challans to the campaign: From the challan management tab, select the challan to be added to the campaign and edit it. In the category field of the challan, select the name of the campaign and save. The challan will be added to the campaign in the Campaign Management tab.   
3. Selecting the challan will display the expenses of the challan in the Expenses grid.   
[Top&uarr;](#top)   
***
## [Book Distribution Scores Announcement Process](#book-distribution-scores-announcement-process)
Book distribution scores records are created after the challan is settled.   
1. Go to Reports -> BookScore Report.   
2. Select a record for which the announcement is to be made from the BookScore List grid.   
3. If the Status is DRAFT then click on the Generate button below the grid. 
4. Select the record and if the Status is GENERATED the click on the Announce button below the grid.   
A dialog will be opened with the scores for announcement. Only the scores for the records of which the Status is ANNOUNCED will be displayed. The scores can be printed by clicking the Print button on the dialog.       
[Top&uarr;](#top)   
***
## [Data Model](#data-model)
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
  * Category - to be removed

**Book Master tab --** It shows 2 tables one is book details and other is stock detils,data model of these tables as follows.   
 _Book List table ::_ 
  * Name -(String) Name of the book
  * Author - Author of the book
  * Publisher - Publisher of the book
  * Category - Ex. Normal, Deluxe, Pocket etc.
  * Type - Ex. Small, Medium, Big, MahaBig etc.
  * Language - Language of the book
  * Alias - Acronym by which the book can be searched in autofill fields
  * Cost Price - Price at which the book is bought by Jivadaya
  * Sell Price - Price at which the book is sold by Jivadaya
  * Stock - Number of books in the stock
  * Reorder Level - Number of books left in the stock when it needs to be reordered
  * Point - Points vary according to the type of the book. 
  * Code - Code for internal use
  * Orderable - Set to false in case Jivadaya wants to temporarily disable the ordering of some book

_BookStock List table ::_   
  * Stock date - Date on which the book stock was added
  * Quantity - Number of books in the stock added
  * Price - Price of the books in the stock added

**Order Management tab --** It shows 2 tables one is order details and other is order item detils,data model of these tables as follows.   
 _BookOrder List table ::_ 
  * Order No - Auto generated when the order is created
  * Order Date - Date on which the order is created
  * Status - Status of order - Draft, Submitted, In-Progress, Fulfilled, Cancelled, Rejected
  * Challan - Challan created for the order
  * IcsId - Ics Id of the book distributor for whom the order has been placed
  * PlacedBy - Name of the book distributor for whom the order has been placed
  * ContactNo - Contact number of the book distributor
  * CreatedBy - Jivadaya person who has created the order
  * Team - Team of individuals who are going to distribute the books with the book distributor. (For announcing scores)
  * Comments - Comments about the order
  
_Book Order Line Item(s) List table ::_ 
  * Name - Name of the book 
  * Quantity - Quantity of the book

**Inward Entry tab --** It shows 2 tables one inward invoice and other is Invoice Line Item(s),data model of these tables as follows.
_Inward invoice table ::_ 
  * Invoice No - Free text entered by the Jivadaya Clerk
  * Date - Date on which the invoice is created
  * Supplier - Supplier name from whom books are being purchased. Book distributor name in case the invoice is for books being returned by the book distributor.
  * Invoice Amount - Amount worth the books purchased from the supplier / returned by the book distributor
  * Status - Status of the invoice - DRAFT, PREPARED, SENT, CANCELLED, PAID, HOLD
  * Comments - Comments about the invoice
  * Due Date - Due date by which the amount is to be paid
  * Payment Reference - Details of the payment made to the supplier   
   
_Invoice Line Item(s) table ::_    
  * Book Name - Name of the book
  * Quantity - Quantity of the book
  * Rate - Rate of the book 

**Challan Management tab --** It shows four grids - Challan list, Challan Line Items, Payments, Donation Record List. Data model of these tables as follows.
_Challan List grid ::_ 
  * ChallanNo - Auto generated when the outward challan is created (when order is issued)
  * ChallanDate - Date on which the challan is created
  * IcsId - Ics Id of the book distributor for whom the challan is created
  * IssuedTo - Name of the book distributor for whom the challan is created
  * PhoneNo - Contact number of the book distributor
  * Status - Status of the challan - DRAFT, PREPARED, SETTLED, CANCELLED, SENT
  * Comments - Comments about the challan
  * SettleDate - Date on which the challan is settled
  * ChallanAmount - Amount of the challan (Total of the line items)
  * PaymentsReceived - Payments received for the challan
  * ReturnValue - Amount yet to be received from the book distributor
  * SaleValue - Amount worth the books distributed
  * SettleAmount - The amount at which the challan was settled
  * Campaign - Campaign for which the challan is created 
  
_Challan Line Item(s) grid ::_   
  * Name - Name of the book
  * Rate - Rate of the book   
  * DiscountedRate - Rate of the book after discount
  * IssuedQuantity - Number of books issued   
  * ReturnQuantity - Number of books returned   
  * SoldQuantity - Number of books sold by the distributor   
  * SaleValue - Total amount for the sold books
   
_Payment(s) grid ::_   
Displays the payments made for the challan so far   
  * Amount - Amount Paid
  * Mode - Mode of payment. For ex. cash, cheque etc.   
  * Details - Details of the payment entered while making the payment
  * Date - Date of the payment
  * Reference - Auto generated reference number for the payment

_ACK Payment(s) for Distributor / Donation Record List grid ::_   
Displays the donation brought by the book distributor      
  * Amount - Donation Amount
  * Mode - Mode of donation. For ex. cash, cheque etc.   
  * Date - Date of the donation
  * Comments - Comments entered while making the donation entry
  * Payment Details - ?
  * Transaction Id - ?
  * ReceiptReceived - ?
  * Creator - Jivadaya Person who has made the donation entry
  * RBNO/RNO - Auto generated number for the donation entered. 
  * Consumed - Amount from the donation consumed for settling challan of the book distributor
  * Available - Amount from the donation still available which can be used for settling challan of the book distributor   

**Campaign Management tab --** It shows four grids - Campaign list, Challan List, Expense(s), Book Price List. Data model of these tables as follows.
_Campaign List grid ::_ 
  * Name - Name of the campaign (should be unique)  
  * Description - Can be any text   
  * FromDate - Date from which the campaign starts   
  * TillDate - Date till which the campaign continues   
  * Category - Category of the campaign.    
  * Status - Can be any one of 'Active', 'Inactive' or 'Deleted'.
   
_Challan List grid ::_ When a campaign is selected from the Campaign List grid, all the challans for the campaign are displayed in the Challan List grid. Data model for the Challan List grid is as follows:
  * ChallanNo - Challan Number   
  * ChallanDate - Creation date of the challan
  * IcsId - IcsId of the book distributor to whom the challan was issued
  * IssuedTo - The book distributor to whom the challan was issued   
  * PhoneNo - Phone Number of the book distributor to whom the challan was issued
  * Status - Status of the challan. Can be one of DRAFT,  PREPARED, SETTLED, CANCELLED or SENT.
  * Comments - Comments about the challan (text entered when the challan was created)
  * SettleDate - If the challan is settled, then the date on which the challan was settled
  * ChallanAmount - Amount of the challan (Total of the line items)
  * PaymentsReceived - Payments received for the challan
  * ReturnValue - Amount yet to be received from the book distributor
  * SaleValue - Amount worth the books distributed
  * SettleAmount - The amount at which the challan was settled
  * Category - Category of the challan. Value in this field is the campaign name in case the challan is created for a campaign   

_Expense(s) grid ::_ When a challan is selected from the Challan List grid, all the expense records for the challan are displayed in the Expense(s) grid. Data model for the Expense(s) grid is as follows:
  * Amount - Expense amount   
  * ExpenseDate - Date of the expense
  * Type - 
  * Category - 
  * Description - Can be any text
  * RaisedOn - Raised on date
  * Status - 
  * ApprovedAmount - Amount approved
  * ApprovalDate - Amount approval date
  * ApprovalComment - Can be any text

_Book Price List grid ::_ Book Price List for a campaign. Data model for the Book Price List grid is as follows:
  * BookName - Name of the book   
  * Author - Author of the book
  * Publisher - Publisher of the book
  * Category - Ex. Normal, Deluxe, Pocket etc.
  * Type - Ex. Small, Medium, Big, MahaBig etc.
  * Language - Language of the book
  * Price - Price of the book   
[Top&uarr;](#top)   
***