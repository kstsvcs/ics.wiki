#### [Top](#top)ics covered
   
**Donation Module**   
[Purpose](#purpose)   
[Roles and Rights](#roles-and-rights)   
[Assigning Individuals to Roles](#assigning-individuals-to-roles)   
[Accepting Donations](#accepting-donations)   
--[A. By walk-in donor](#a-by-walk-in-donor)   
--[B. Collected by collector](#b-collected-by-collector)    
--[C. Online Donation](#c-online-donation)   
--[D. Through Bank Transfer](#d-through-bank-transfer)   
--[E. By Donation Executive or Patron Care](#e-by-donation-executive-or-patron-care)   
----[Donation Record Entry by Donation Executive or Patron Care](#donation-record-entry-by-donation-executive-or-patron-care)   
----[Creating Donation Receipt by Donation Admin](#creating-donation-receipt-by-donation-admin)   
------[Linking the Donor](#linking-the-donor)   
------[Matching the Donor](#matching-the-donor)   
--[F. ECS Donations](#f-ecs-donations)   
----[Creating user and assigning role](#creating-user-and-assigning-role)   
----[Associating scheme and commitment to the ecs donor](#associating-scheme-and-commitment-to-the-ecs-donor)   
----[Uploading ECS Donations](#uploading-ecs-donations)   
--[G. Hundi Collection](#g-hundi-collection)   
[Receipt Book Management](#receipt-book-management)   
--[Creation](#creation)   
--[Issue](#issue)   
--[Returning a Receipt Book](#returning-a-receipt-book)   
---[Return](#return)   
---[QuickReturn](#quickreturn)   
--[Data Entry](#data-entry)     
[Data Model](#data-model)   
--[Individual](#individual)   
--[Donation](#donation)   
--[Donation Record](#donation-record)    
--[Receipt Book](#receipt-book)   
--[Life Patron Card](#life-patron-card)   
   
**Course Management Module**   
***
# Donation Module
## [Purpose](#purpose) 
To receive Laxmi   
    <div align="right"> [Top&uarr;](#topics-covered) </div>   
***
## [Roles and Rights](#roles-and-rights)
Following are the commonly used roles in the Donation module: 
### Donation Admin
Master data configuration, corrections in the donation, donation entry, donation record entry, convert donation record to donation, creating and linking donor, matching donor, issuing receipt books
### Donation Manager
Linking donation, matching donor   
### Donation Executive   
Creating Donation Records for their department
### PatronCare
Creating Donation Records for any department, can have team, can maintain contacts
### Individual Admin (Data Clean)
Pending DQ, Create Individual, Merge Individuals
### Receiver
Donation Entry, Donation Record creation, convert donation record to donation, Receipt book issuing
### FundsReceiver
Applicable when the Accounts module is configured. FundsReceiver accepts the Laxmi and cheques from seva office, Accept/Reject EDTR, hands over the Laxmi and cheques to Funds Depositor
### FundsDepositor
Applicable when the Accounts module is configured. FundsDepositor deposits Laxmi and cheques to the bank, Enters acknowlegdment number given by the bank in the system   
    [Top&uarr;](#topics-covered)   
***
## [Assigning Individuals to Roles](#assigning-individuals-to-roles)
1. Login as system admin.
2. Go to Individual -> Create an individual to be assigned to the role.
3. Go to Role and in the Role List, select the role.
4. Click on the AssignIndividual button at the bottom of the gridlist.
5. Enter the details and click the Assign button.
The role will be assigned to the individual and login id will be provided if relevant.

## [Accepting Donations](#accepting-donations)
### Donations can be accepted in seven ways:
### [A. By walk-in donor](#a-by-walk-in-donor)
![Walk-in donors](https://cloudinary.com/console/media_library/asset/image/upload/Donation_Workflow_By_walk-in_donors.jpg "Walk-in donors")   
When the donor gives donation directly in the seva office (to the receiver with role 'Receiver'), donations are entered in the Donation table and a system generated receipt is issued. 80G is not applicable for cash payments.   
There may be multiple individuals present in the system with the same name. Also it may happen that the record of the donor in Individual table may already be present in ICS. Multiple records of the same donor with slight variations may also be present. Hence data cleaning is required. So we have to merge the individuals if they refer to the same person.
1. Login with the receiver role.
2. Search for the donor in Individuals.   
3. If more than one individual found with same details then merge the individuals and edit and modify the details if required.   
4. If individual exists, then on show individual page, click on the Donations tab to view previous donations of the individual. To enter the collector of the donation, ask the donor if he/she is in touch with any collector of previously given donations or who has inspired him/her to give this donation. If no, then Seva Office is the collector. Click on the Donation button on the navigation bar of the Show Individual page. Icsid of the donor will be automatically populated on the Donation Entry page.
5. If individual does not exist, go to the Donation Entry page.   
6. Accept the donation from the donor.   
7. Enter the donation details and create donation.   
8. Give receipt to the donor.   
#### [Issuing Receipt to walk-in donor](#issuing-receipt-to-walk-in-donor)
80G receipt is not issued for cash donations.   
It is issued for cheque / card / RTGS / online transfer donations which are above Rs. 1000.   
There are two types of stationary in the seva office. One is for printing the 80G receipt and another for non-80G receipt.   
   
**For printing the donation receipt:**    
1. Open the donation for which receipt is to be printed by clicking on the donation id on the Donation List or Gridlist page.
2. For printing 80G receipt, insert the stationary for 80G receipt in the printer and click on the PrintReceipt button.
3. For printing non-80G receipt, insert the stationary for non-80G receipt in the printer and click on the PrintReceipt button.
4. In case a donor misplaces 80G receipt and wants it again, insert the stationary for non-80G receipt in the printer and click on the RePrintTaxReceipt button.   
    [Top&uarr;](#topics-covered)    
### [B. Collected by collector](#b-collected-by-collector)    
Receipt books are issued to collectors who collect donations for the temple. Devotees who collect donations are assigned the role 'Collector'. After collecting donations, the receipt books along with donations are handed over by the collector to the receiver who makes the data entry. (In case of patron care collectors, the data entry may be done by the patron care devotees themselves). Dummy donations are created in **donation_record** table by users with role 'Donation Executive' or users with role 'PatronCare'. In case the PatronCare devotee is making a donation record entry, receipt book number and receipt number are mandatory fields. The receipt book can be generated through icsadmin user through ReceiptBook under 'ADVANCED' tab. _Receipt is created for the donation record by the user with role DonationAdmin after which this dummy donation becomes visible to the user with role 'DonationManager'._ who matches the  donor name and the donation is shifted from the **donation_record** to the **donation** table.   
**Why Dummy Donations?**   
The person making donation/donation record entry may have to give receipt to the donor and there is no time for searching for the donor in the database and merging individuals in case multiple records for same individual are found. Hence the donor details are entered on the donation/donation record entry page as told by the donor and a receipt is given to the donor. Later on, the donor name is searched for and matched with existing individuals. If individual with same details is found then donor is linked to that individual. If multiple individuals with same details are found then they are merged and may be updated for details if required. If individual with details of the donor is not found in the system then an individual is created and donation is linked to that individual.
1. Login with the receiver role.   
2. Go to Bulk Donation page, enter the Receipt book and the donation details and create.   
3. Login with the role Donation Admin / Donation Manager.   
4. Go to Dummy Donations page and open the donations from the Dummy Donations list and map donations.   
    [Top&uarr;](#topics-covered)   
### [C. Online Donation](#c-online-donation)    
Online donation refers to the donation made using temple's website and donating via payment gateway.   
The concerned person keeps downloading the bank statements periodically to check for any donations received. The donation entries are then made in ICS.
1. Download bank statements to see if any donations received.   
2. If donation received, then check email if the donor has sent any email giving details of donation such as scheme, collector etc.   
3. Login as receiver.   
4. Search for the donor in Individuals.   
5. If more than one individual found then merge the individuals and edit and modify the details if required.    
6. If individual exists, click on the Donation button on the navigation bar of the Show Individual page. Icsid of the donor will be automatically populated on the Donation Entry page.   
7. If individual does not exist, go to the Donation Entry page.   
8. Enter the donation details and create donation.   
    [Top&uarr;](#topics-covered)   
### [D. Through Bank Transfer](#d-through-bank-transfer)   
This is the type of donation when one directly transfers to ISKCON's bank account.
The concerned person keeps downloading the bank statements periodically to check for any donations received. The donation entries are then made in ICS.
1. Download bank statements to see if any donations received.   
2. If donation received, then check email if the donor has sent any email giving details of donation such as scheme, collector etc.   
3. Login as receiver.   
4. Search for the donor in Individuals.   
5. If more than one individual found then merge the individuals and edit and modify the details if required.    
6. If individual exists, click on the Donation button on the navigation bar of the Show Individual page. Icsid of the donor will be automatically populated on the Donation Entry page.   
7. If individual does not exist, go to the Donation Entry page.   
8. Enter the donation details and create donation.   
    [Top&uarr;](#topics-covered)   
### [E. By Donation Executive or Patron Care](#d-by-donation-executive-patron-care)
**Donation executive** is the person in every department (for ex., Kitchen, Jivadaya etc.) who is responsible for collecting donations given for that particular department. S/he can collect donations for only her/his department.   
**Patron Care** person is a person who cultivates people into devotion. People may give her/him donations. It is necessary that a person is approached by only one person from ISKCON for donations and not pestered by many devotees. Patron care person is the contact point of the people whom s/he is cultivating.   
Every department has a cost center to maintain budget/expense related transactions. There are schemes under which donations are accepted for each department. For example, there may be a scheme in the Jivadaya department under which there is a discount on the Bhagavad Gita during book distribution marathon.      
_Donation executive can collect donations under the schemes under his own cost center whereas patron care person can collect donations under any scheme under any cost center._   
Donation Executive and Patron Care person can create only Donation Records which is later on converted into a Donation by the Donation Admin.   
#### [Donation Record Entry by Donation Executive or Patron Care](#donation-record-entry-by-donation-executive-or-patron-care)
When the donation executive / patron care person receives a donation, he follows the following steps:   
1. Login with a user with the role Donation Executive (or Donation Admin) / Patron Care.
2. Click on the 'Donation Record' tab. 'Donation Record Entry' page will be displayed.
3. Enter the details and create a donation record.
4. On the DonationRecord list page, the donation record will be listed with member as the dummy donor (individual with role ACKDONOR).
5. The Donation Executive then goes to the Donation Admin who creates a donation receipt.
#### [Creating Donation Receipt by Donation Admin](#creating-donation-receipt-by-donation-admin)
1. Login with a user with role DonationAdmin.
2. Click on the 'Donation Record' tab. The donation record entered by the donation executive will be listed in the grid.
3. Select the donation record and click on the CreateDonationReceipt button. Donation will get created.
4. Click on the Donation tab.
5. Click on the 'Donation List' button on the menu bar.
6. Select the donation created. Donation details will be displayed on the 'Show Donation' page.
#### [Linking the Donor](#linking-the-donor)
1. Click on the LinkDonor button on the 'Show Donation' page.
2. On the 'Link Donor' page, enter the details and click on update.
#### [Matching the Donor](#matching-the-donor)
1. Click on the MatchDonor button on the 'Show Donation' page.
2. Matching individuals, if any, will be displayed in the list of matching individual(s). Select if any matching individual and click on 'Link to Selected Individual' button. If no matching individuals are listed or if the donor is not one of the listed individuals, then click on the 'Create and Link' button to create the individual and link to the donation.       
    [Top&uarr;](#topics-covered)   
### [F. ECS Donations](#e-ecs-donations)
Donations can be given via ecs by the donors. Accepting ecs donations is done by the following process:
#### [Creating user and assigning role](#creating-user-and-assigning-role)
1. Login as icsadmin.   
2. Create a user and assign the roles 'Donation Executive' and 'ReceiverECS' from role/gridlist page with department to which the scheme belongs against which ecs donations are to be accepted.   
#### [Associating scheme and commitment to the ecs donor](#associating-scheme-and-commitment-to-the-ecs-donor)
1. Login as the above user and from Search page, serach for the ecs donor and click on the legal name to go to the individual/show page.   
2. Click the AssociateScheme link.   
3. Enter the details. Do not select Centre. The most important field is ConsumerNo ie a unique identifier that is used later in many steps. It is returned by the bank when the ECS form is submitted to the bank. Click Create.
4. Go to the Show Individual page and check if the just created Scheme Membership is displayed in the SchemeMembership List grid in the SchemeMemberships tab.   
5. Click on the commitment tab and add the record in the Commitment List grid with ECSMandate as the Consumer Number mentioned in #3 above. Save.   
#### [Uploading ECS Donations](#uploading-ecs-donations)
1. Go to the 'Upload ECS Donations' tab and browse the csv file with the columns 'Consumer code', 'TPSL Transaction ID', 	'Customer Name', 'Amount', 'Date', 'Reason Code', 'Reason description'.   
_Sample data: 1234,1629914037,ECS Donor,2200,20170912,,_   
TPSL Transaction ID is returned by the bank for each transaction.   
Click on 'Process Data' and click Ok on the confirmation dialog.   
2. 'Processing DonationRecord' page will be displayed. If the data under Details column in the table is displayed on a white background, then click on 'Upload Data'. Else correct the data in the csv file according to the message in the data under Details column and upload the file again.   
3. DonationRecord Upload Message will be displayed. If file is uploaded successfully, 'DonationRecord List' link can be clicked to view the donation record and 'CREATE DONATION' link can be clicked to convert the donation record into a donation.   
    [Top&uarr;](#topics-covered)   
### [G. Hundi Collection](#f-hundi-collection)
If in the donation collected by collector, the donor information is insufficient and donation amount is less, then the donation is marked as Hundi Collection.   
    [Top&uarr;](#topics-covered)   
***
## [Receipt Book Management](#receipt-book-management)
Receipt books are required when the Laxmi is collected by collectors outside the seva office. Donors are given receipts against the donations made. Receipt books are created in the system.
### [Creation](#creation)   
For creating receipt books in the system:
1. Login as Donation Admin
2. Click on Advanced tab, then click on ReceiptBookMaster link under 'Master Data Management' in the left menu. 'ReceiptBook List' page will be displayed.
3. Click on the 'New ReceiptBook Bulk' button on the menu bar. Enter the details (for ex., Category = 'PatronCare', Book Series = 'A', Book Serial Number = 1, Starting Receipt Number = 1, Num Pages = 25, Last Book Serial Number = 10, Status = 'Blank') and click on Create button.
(Bulk donation entry is not possible if number of receipts on the receipt book > 25).   
    [Top&uarr;](#topics-covered)   

### [Issue](#issue)   
Receipt books can be issued to collectors who collect donations from donors. Entry has to be made in the system while issuing receipt books to collectors.   
In case if the donor gives donation directly in the seva office, the collector for the donation is automatically set as 'Default Collector'.
1. Login as Donation Admin   
2. Click on 'Receipt Book' tab, then click on the 'Issue ReceiptBook' link on the navigation bar.   
3. On the 'Issue ReceiptBook' page, enter the details and click on 'Issue'.   
Two copies of acknowledgement are taken - one for the issuer and the other for the collector with the signatures of both the issuer and the collector.   
    [Top&uarr;](#topics-covered)   

### [Returning a Receipt Book](#returning-a-receipt-book)
When a collector comes with the collection to the seva office and wants to return the receipt book, the receiver clicks on the QuickReturn button, enters details and clicks on the Return button.   
The receiptBookIssued status becomes SUBMITTED.   
In case there is no collection then the receiptBook status becomes BLANK. The receipt book can be re issued to another collector. If there is some collection then the receiptBook status becomes RETURNED.   
Two copies of the acknowledgement are printed out of which one is signed and given to the collector and signature of the collector is taken on the other and kept in the seva office.    
The donations are entered on the Bulk Donation page. The AutoReturn check box is checked.   
   
If the collector wants to deposit some collection and receipts in the seva office and wants to take the receipt book back for further collection, then the donations are entered on the Bulk Donation page with the AutoReturn check box unchecked.   

There are two ways by which entry for return of receipt books can be made in the system:

#### 1. [Return](#return)
Entry has to be made in the system when a collector returns receipt book with the donation collected.
1. Login as Donation Admin   
2. Click on 'Receipt Book' tab, then click on the Receipt Book name which is to be returned in the grid.
3. On the 'Return ReceiptBookIssued' page, change the status to appropriate value, enter the other details and click Update.   
Two copies of acknowledgement are taken - one for the issuer and the other for the collector with the signatures of both the issuer and the collector.   
    [Top&uarr;](#topics-covered)   

#### 2. [QuickReturn](#quickreturn)   
More commonly used for returning receipt books than Return. Entry for return of multiple receipt books can be made using this functionality.
1. Login as Donation Admin   
2. Click on 'Receipt Book' tab, then click on the QuickReturn link in the navigation bar.
3. On the 'Return Receipt Book' dialog, enter the details and click Return.   
    [Top&uarr;](#topics-covered)   

### [Data Entry](#data-entry)
To enter the donations collected in the system:
1. Login as a receiver. (In case of patron care collectors, the data entry may be done by the patron care devotees themselves).   
Donation entries can be made either one by one or in bulk.   
**A. Donation Entry one at a time:**
2. Go to Donation tab. 
3. Enter the details for a receipt and click Create.
4. Similarly make donation entries for each receipt.   
**B. Donation Entry in Bulk:**
2. Go to Donation tab.
3. Click on Bulk Donation in navigation bar.
4. On the 'Create Bulk Donations for Receipt Book' page, enter the receipt book and click Next.
5. On the 'Bulk Entry of Donations for Receipt Book', enter the details for the receipt and click Create.   
    [Top&uarr;](#topics-covered)   

## [Reports](#reports)
Daily Transaction Report is the report which gives the details of funds received by a receiver in a given date range.
1. Go to Reports tab.
2. Click on 'Daily Transaction Report' link.
3. On the 'Daily Transaction Report' page, enter the details and click Report.   
    [Top&uarr;](#topics-covered)   
***
## [EDTR](#edtr)
As the donations are entered in Donation table, EDTR (E Daily Transaction Report) gets populated which is in 'PENDING' state. After the data entry is done, at the end of the day the receiver marks the EDTR as 'SUBMITTED' through the Daily Transactions Report tab. The receipt books with donations and a print out of the EDTR taken through report are handed over to funds receiver in the accounts office. Each receiver bundles his own cash and cheque collection and hands over to the funds receiver who in the accounts office who cross checks the sum of the Laxmi and entries in the EDTR. The funds receiver marks the EDTR as 'ACCEPTED' or 'REJECTED'. _If it is rejected then the receiver marks it as 'PENDING' and tallies the entries._ If the EDTR is ACCEPTED then the funds receiver segregates the Laxmi according to the cost centers.   
The Laxmi is deposited by the funds depositor to different bank accounts according to the collections of different cost centers.   
For VOICE, the Laxmi is deposited in the common VOICE account in the bank and distributed next month to each cost center as their budget according to the donations received by each cost center.   

Login with a user with role AccountsAdmin -> Expense Management tab -> Configurations -> Locks -> Set the DMS_EDTR lock to 'Yes' so that the receiver will not be able to enter any donations once he has submitted the EDTR for the day.   
    <div align="right"> [Top&uarr;](#topics-covered) </div>   
    
***   
## [Data Model](#data-model)
**[Individual](#individual) tab --** It shows Individual list table,data model of this table as follows   
 _Individual List table ::_
  * IcsId -(Long) Its a system generated unique id given to the Individuals when one be a part of ICS.
  * Legal Name -(String) Individual's real Name.
  * Initiated Name -(String) initiated name(if any) of an Individual
  * DoB -(Date) date of birth of an individual.
  * Address -(String) Address of an individual.
  * Phone -(String) Mobile No of an individual
  * Email -(String) Email id of an individual
  * Relationships - (Relationship) relation with family  or any individual.
  * Roles - (Role) role of the individual. eg. Collector,Guru,Counselor, counsellee,father,Mother etc
  * Status - (String) present status of an individual. eg. Active,Inactive.
  * Category - to be removed   
    [Top&uarr;](#topics-covered)   
   
 **[Donation](#donation) tab --**    
_Donation Entry form_ : It shows the Donation Entry form, data model for which is as follows    
  * Donor's IcsId - Ics Id of the donor.
  * Donor Name - Donor's Name.
  * Address - Address of the donor.
  * City - City of the donor.
  * State - State of the donor.
  * Country - Country of the donor.
  * Pin - PIN Code of the donor.
  * Contact number - Mobile No of the donor.
  * Email - Email id of the donor.
  * IT PAN - PAN number of the donor.
  * Collection Type - Can be one of 'Donation','Donation in Kind','Sale','Sale of Scrap','Sale of Books','Sukriti Deposit','Safe Custody Deposit','Settlement of loan / advances','Hundi Collections'
  * 80G - Whether 80G receipt is to be printed for the donation.
  * CostCenter - Cost Center for which the donation is entered.
  * Scheme - Scheme under which donation is entered.
  * Payment Mode - Can be Cash, Cheque, DemandDraft, Card, DebitCard, Kind, ECS, NEFT, Transfer, RTGS, ONLINE, AgainstDonation, RTGS. Donation in 'Kind' refers to donations which are in the form of things and not monetory donations. For example, grocery, construction material, vehicles, instruments etc.    
  * Amount - Amount of donation
  * Receipt Book No - Receipt book number of the receipt being issued
  * Receipt No - Receipt number of the receipt being issued
  * Collected By - Donation collected by (name of the collector). 
  * Remarks - Can be any text

_Donation List page_ : It shows the Donation List, data model for which is as follows    
  * Id - Donation id
  * SubmissionDate - Date on which the donation is submitted to the receiver
  * BookNo - Receipt book number of the receipt being issued
  * Receipt No - Receipt number of the receipt being issued
  * Donated By - Actual donor name after linking
  * Remarks - Remarks entered while making the donation entry
  * DonorName - Donor name entered while making donation entry
  * Collected By - Donation collected by (name of the collector). 
  * Amount - Amount of donation
  * Received By - Name of the receiver. 
  * Invite for Event - Check it and Click on the 'Invite for Event' button if the donor is to be invited for an event.

_Bulk Donation form_ : It shows the Bulk Donation Entry form, data model for which is as follows   
  * Receipt book - Receipt book for which the bulk donation is to be made
  * Issued to - The devotee whom the receipt book is issued to in the seva office (may be a collector or may further distribute the receipt books to collectors in the counsellee group to collectors)
  * New Collector - Name of collector in case if the devotee to whom the receipt book is issued in seva office has further given the receipt book to another collector.
  * Autoreturn receipt book - to be removed
  * Receipt No - Receipt number in the receipt book
  * Receipt Date - ?
  * Amount - Donation Amount 
  * Scheme - Scheme under which the donation is received
  * Donor Name - Name of the donor
  * Cash? - Mode of donaiton
  * Cheque No - Cheque number, in case donation is received by cheque
  * Cheque Date - Cheque date, in case donation is received by cheque
  * Bank - Bank, in case donation is received by cheque
  * Bank Branch / Card Type - Bank Branch in case the donation is received by cheque or Card Type if the donation is received by card
  * Address - Address of the donor
  * Contact Number - Contact Number of the donor
  * Email Id - Email Id of the donor
  * IT PAN - PAN number of the donor
  * Comment - Comment can be any text   
    [Top&uarr;](#topics-covered)   
   
 **[Donation Record](#donation-record) tab --**    
_DonationRecord List_ : It shows the Donation Record List, data model for which is as follows    
  * Scheme - Scheme under which the donation was made
  * Member - Donor
  * Amount - Donation amount
  * Mode - Can be Cash, Cheque, DemandDraft, Card, DebitCard, Kind, ECS, NEFT, Transfer, RTGS, ONLINE, AgainstDonation, RTGS
  * Donation Date - Date on which the donation was made
  * Comments - Comments entered 
  * Payment Details - 
  * Transaction - 
  * Center - Center for which donation was made
  * ReceiptReceivedStatus - 
  * Creator - Creator of the donation record
  * RBNO - Receipt book number of the receipt issued
  * RNO - Receipt number of the receipt issued
  * LinkedDonation - Donation which is linked to the donation record

_DonationRecord Create_ : It shows the Donation Record Create form, data model for which is same as Donation Entry form   
    [Top&uarr;](#topics-covered)   
   
 **[Receipt Book](#receipt-book) tab --**    
_ReceiptBookIssued List_ : It shows the Donation Record List, data model for which is as follows    
  * Batch Id - Batch Id of the receipt book if it is created in a batch
  * Id - ID of the receipt book
  * Receipt Book - Receipt Book
  * Issued to - Devotee to whom the receipt book is issued
  * Councellor - Councellor of the devotee to whom the receipt book is issued
  * Issue Date - Date on which the receipt book was issued
  * Return Date - Date on which the receipt book was returned
  * Status - Status of the receipt book 
  * Cash - 
  * Cheque - 
  * Comments - 

_Issue ReceiptBook form_ : It shows the Issue ReceiptBook form, data model for which is as follows
  * Receipt Book(s) - Receipt Book to be issued
  * Issued To - Devotee to whom the receipt book is being issued
  * Councellor - Councellor of the devotee to whom the receipt book is being issued
  * Issue Date - Date on which the receipt book is being issued
  * Comments - Can be any text

_Receipt Book Issued Status grid_ : It shows the Receipt Book Issued Status grid, data model for which is as follows    
  * BookSeries - Receipt book series
  * BookNo - Receipt Book number
  * IssuedTo - Devotee to whom the receipt book is issued
  * NumDonations - Number of donations collected through the receipt book (number of receipts issued)
  * DonationAmount - Totla amount of donation collected through the receipt book
  * BookStatus - Can be one of 'Submitted', 'Filled', 'Partly Filled', 'Blank', 'Lost', 'Damaged', 'Faulty', 'Hold'.   
   
_ReceiptBook List grid_ : It shows the Receipt Book List grid, data model for which is as follows    
  * Id - Receipt book id
  * Category - Receipt book category
  * Book Series - Receipt book series
  * Book Serial Number - Receipt book serial number
  * Status - Status of the Receipt book. Can be one of 'Submitted', 'Filled', 'Partly Filled', 'Blank', 'Lost', 'Damaged', 'Faulty', 'Hold'.   
  * Comments - Can be any text

_Create ReceiptBook form_: To create receipt books in bulk starting from the 'Book Serial Number' to 'Last Book Serial Number'. Data model is as follows:
  * Category - Receipt book category. For ex., 'PatronCare'.
  * Book Series - Receipt book series. For ex., 'A'.
  * Book Serial Number - Receipt book serial number. For ex., 1.
  * Starting Receipt Number - Starting Receipt Number for the receipt book. For ex., 1.
  * Num Pages - Number of receipts in the receipt book. For ex., 25.
  * Last Book Serial Number - Serial Number of the last receipt book. For ex., 10.
  * Status - Can be one of 'Blank' or 'Hold'.
  * Comments - Can be any text.   
    [Top&uarr;](#topics-covered)   
     
 **[Life Patron Card](#life-patron-card) tab --**    
_LifePatronCard List_ : It shows the _LifePatronCard List, data model for which is as follows:    
  * Life Patron Card Id - Life Patron Card Id (as in database)
  * Life Patron Card Number - Allocated number for life patron card by the authority
  * Life Patron - Name of life patron
  * Patron Care Dept Collector - Patron Care Collector for the life patron
  * NVCC Representative - Point of contact in NVCC for the life patron
  * Card Status - Status of the card in the workflow after new life patron card is created. Can be one of 'Form Submitted by Patron Care Dept To NVCC', 'Form Sent To Juhu', 'Card Arrived', 'Card Delivered'.   
 
_Edit LifePatronCard_ : 
* Life Patron Card Number - Life Patron Card Number to be allocated by the authorised inidivdual
* Life Patron - The Life Patron on whose name card is to be issued
* Use This Name? - To be checked if the displayed life patron is to be used. Else uncheck the check box and provide the life patron in the text box.
* Name on Card - The name that would appear on the life patron card.
* Patron Care Collector - Patron Care Collector for the life patron
* Use This Name? - To be checked if the displayed patron care collector is to be used. Else uncheck the check box and provide the patron care collector in the text box.
* NVCC Representative - Point of contact in NVCC for the life patron
* Use This Name? - To be checked if the displayed NVCC Representative is to be used. Else uncheck the check box and provide the NVCC Representative in the text box.
* Date Form Submission Patron Care Dept To NVCC - Date of Form Submission Patron Care Dept To NVCC
* Date Form Sent To Juhu - Date on which Form is Sent To Juhu
* Date Card Arrival - Date of Card Arrival
* Date Card Delivery - Date of Card Delivery
* Duplicate - To be checked if the card is a duplicate one (in case the original card was misplaced / damaged, duplicate card is provided)
* Card Status - Status of the card. Can be one of: 'Form Submitted by Patron Care Dept To NVCC', 'Form Sent To Juhu', 'Card Arrived' or 'Card Delivered'.   
    [Top&uarr;](#topics-covered)   
***
# Course Management Module
## Purpose
To manage courses and related activities
## About the Course Management Module
MasterCourse is the main course under which a course is defined. For ex., IDC can be a master course and 'IDC April' can be a course. The classes held under a course are termed as Events. For ex, the class held on 1st April at 10.00 am is an event under the 'IDC April' course. Individuals registered for the course are listed in the Individual List for the course.    
   
The course related activities like creating mastercourse, adding individuals to course, adding the assessment related records are done by the course admin. The individuals are assigned to this role who can then login and perform the activities related to their role.   
   
The individuals with the role CourseAdmin may belong to a different departments in the temple for which they can access the course module. For ex., a person in the deity department can access the courses in his own department. Department is created in the system by the system administrator who also creates individuals to use the course module and assigns them to the CourseAdmin role.      
    [Top&uarr;](#topics-covered)   
***
## Roles and Rights
### Course Admin
CRUD operations on Master Course, Course, Instructor, Content, Assessment, Individual Assessment, Individual for Course, Event for Individual   
    [Top&uarr;](#topics-covered)   
***
## Creating a Department
1. Login as system admin.
2. Go to Centre tab.
3. Select the centre from the Centre gridlist and click on the '+' button at the bottom of the Department List grid.
4. Enter the department name and other details on the dialog opened. Select the cost center and submit.   
    [Top&uarr;](#topics-covered)   
***
## Assigning Individual to Role
First we create an individual and then assign him to the role.
1. Login as system admin.
2. Go to the Individual tab and click on the Create button.
3. Enter the details of the individual and click Create. The individual will be created.
4. Go to Role tab.
5. Select the role CourseAdmin from the Role list 
6. Click on the AssignIndividual button at the bottom of the grid.
7. On the opened 'Add Role to Individual' dialog, enter the Individual created in step #3 above and Department and click the Assign button.
The individual will be assigned to the role CourseAdmin and a login id will be given. The course admin can use this login id and same as password to access the course module.   
    [Top&uarr;](#topics-covered)   
***
## Creating a MasterCourse
Master Course can be created in 2 ways:   
**By Adding Record**
1. Login with the role Course Admin.
2. Click on the MasterCourse link on the Course page.
3. Click on the + button at the bottom of the Master Course List grid.
4. Enter the details on the Add Record dialog and click Submit.    
   
**Bulk Upload**
1. Login with the role Course Admin.
2. Click on the MasterCourse link on the Course page.
3. Click on the 'Choose File' button for 'Bulk Upload' at the bottom of the page.
4. Select the file and click on the Open button on the dialog.
5. Click the 'Upload Master Course' button.   
    [Top&uarr;](#topics-covered)   
***
## Creating a Course
1. Login with the role Course Admin.
2. Click on the + button at the bottom of the Course List grid.
3. Enter the details on the Add Record dialog and click Submit.    
    [Top&uarr;](#topics-covered)   
***
## Adding Instructors for the course
1. Click on the MasterCourse link on the Course page.   
2. Select Master Course in the Master Course List grid.   
3. Select the Course in the Course List grid.   
There are two ways to add instructors:   
a. Click the + button at the bottom of the Instructor List grid, add details on the 'Add New Instructor' dialog opened and click Submit.
b. Click the 'ByRole' button at the bottom of the Instructor List grid, select the role(s) in the dialog opened and click Submit.   
    [Top&uarr;](#topics-covered)   
***
## Updating Instructors for the course
1. Click on the MasterCourse link on the Course page.
2. Select Master Course in the Master Course List grid.
3. Select the Course in the Course List grid.
4. Select the Instructor in the Instructor List grid.
4. Click on the Update (pencil) button at the bottom of the grid, make the modifications and click save button at the bottom of the grid.   
    [Top&uarr;](#topics-covered)   
***
## Adding Content for the course
1. Click on the MasterCourse link on the Course page.
2. Select Master Course in the Master Course List grid.
3. Select the Course in the Course List grid.
4. Click the + button at the bottom of the Content List grid, add details on the dialog opened and click Submit.   
    [Top&uarr;](#topics-covered)   
***
## Updating Content for the course
1. Click on the MasterCourse link on the Course page.
2. Select Master Course in the Master Course List grid.
3. Select the Course in the Course List grid.
4. Select the Content in the Content List grid.
4. Click on the Update (pencil) button at the bottom of the grid, make the modifications and click save button at the bottom of the grid.   
    [Top&uarr;](#topics-covered)   
***
## Adding Individuals for the Course
Login with the role Course Admin.   
Individuals attending the course can be added in 5 ways:   
**Adding record using the + button on the grid**   
1. Select the Course in the Course List grid.
2. Click on the + button at the bottom of the grid.
3. Enter the details on the dialog and click submit.
   
**By ics id**   
1. Select the Course in the Course List grid.
2. Click on the ByIcsid button at the bottom of the grid.
3. Enter comma separated ics ids in the text area on the dialog and click submit.
   
**By Role**   
1. Select the Course in the Course List grid.
2. Click on the ByRole button at the bottom of the grid.
3. Select the role(s) from the Role(s) list on the dialog and click submit.
   
**By Individual**   
1. Select the Course in the Course List grid.
2. Click on the ByIndividual button at the bottom of the grid.
3. Enter individual name in the text box on the dialog and click submit.   
   
**Bulk Upload**
1. Click on the Choose File button for 'Bulk Upload IndividualCourse' at the bottom of the page.
2. Select the file and click on the Open button on the dialog.
3. Click the UploadIndCourse button.   
    [Top&uarr;](#topics-covered)   
***
## Making Payment for the Course
1. Select the course in the 'Course List' grid.
2. Select the individuals in the 'Individuals Course List' grid and click the Pay button at the bottom of the grid.
3. Enter the details on the Payment Reference dialog and click the Submit button.   
    [Top&uarr;](#topics-covered)   
***
## Exporting Individuals
1. Select the course in the course list grid
2. Select the individuals in the 'Individuals Course List' grid and click the Export button at the bottom of the grid.   
    [Top&uarr;](#topics-covered)   
***
## Sending SMS/Email to the Individuals for the Course
1. Select the Individuals in the 'Individuals Course List' grid and click on the SMS/EMAIL button.
2. Enter the details on the dialog opened and click the Send button.   
    [Top&uarr;](#topics-covered)   
***
## Printing the Payments
1. Select Course from the Course List grid.
2. Select the Individual from the 'Individuals Course List' grid.
3. Select the Payment in the Payment(s) List grid.
4. Click on the Print button at the bottom of the grid.   
    [Top&uarr;](#topics-covered)   
***
## Adding Events
Events can be added in two ways:
**By adding Record**
1. Select the Course in the Course List grid.
2. Click on the + button at the bottom of the Event List grid.
3. Enter the details on the 'Create New Event' dialog and click Submit.   
   
**Bulk Upload**
1. Select the Course in the Course List grid.
2. Click on the UploadEvent button at the bottom of the Event List grid.
3. Select the csv file and upload.   
    [Top&uarr;](#topics-covered)   
***
## Updating Event
1. Select the Course in the Course List grid.
2. Select Event in the Event List grid.
3. Click on the update (pencil) button at the bottom of the grid.
4. Modify the fields and click the save button at the bottom of the grid.   
    [Top&uarr;](#topics-covered)   
***
## Deleting Event
1. Select the Course in the Course List grid.
2. Select Event in the Event List grid.
3. Click on the delete button at the bottom of the grid.   
    [Top&uarr;](#topics-covered)   
***
## Downloading Attendance Sheet for the Event
1. Select the Course in the Course List grid.
2. Select Event in the Event List grid.
3. Click the DA button at the bottom of the grid.   
    [Top&uarr;](#topics-covered)   
***
## Uploading Attendance Sheet for the Event
1. Select the Course in the Course List grid.
2. Select Event in the Event List grid.
3. Click the UA button at the bottom of the grid.   
4. Select the csv file and upload.   
    [Top&uarr;](#topics-covered)   
***
## Uploading Event Participant from Individual Course
1. Select the Course in the Course List grid.
2. Select Event in the Event List grid.
3. Click the UEP button at the bottom of the grid.   
4. Select the csv file and upload.   
    [Top&uarr;](#topics-covered)   
***
## Deleting Event Participant(s)
1. Select the Course in the Course List grid.
2. Select Event in the Event List grid.
3. Select the Event Participant(s) in the Event Participant List grid.
3. Click the delete button at the bottom of the grid.   
    [Top&uarr;](#topics-covered)   
***
## Marking the Event Participant(s) as Invited
1. Select the Course in the Course List grid.
2. Select Event in the Event List grid.
3. Select the Event Participant(s) in the Event Participant List grid.
3. Click the Inv button at the bottom of the grid.   
    [Top&uarr;](#topics-covered)   
***
## Marking the Event Participant(s) as Confirmed
1. Select the Course in the Course List grid.
2. Select Event in the Event List grid.
3. Select the Event Participant(s) in the Event Participant List grid.
3. Click the Conf button at the bottom of the grid.   
    [Top&uarr;](#topics-covered)   
***
## Marking the Event Participant(s) Apologies
1. Select the Course in the Course List grid.
2. Select Event in the Event List grid.
3. Select the Event Participant(s) in the Event Participant List grid.
3. Click the Apo button at the bottom of the grid.   
    [Top&uarr;](#topics-covered)   
***
## Marking the Event Participant(s) as Attended
1. Select the Course in the Course List grid.
2. Select Event in the Event List grid.
3. Select the Event Participant(s) in the Event Participant List grid.
3. Click the Att button at the bottom of the grid.   
    [Top&uarr;](#topics-covered)   
***
## Marking the Event Participant(s) as Absent
1. Select the Course in the Course List grid.
2. Select Event in the Event List grid.
3. Select the Event Participant(s) in the Event Participant List grid.
3. Click the Abs button at the bottom of the grid.   
    [Top&uarr;](#topics-covered)   
***
## Updating Comments for the Event Participant(s)
1. Select the Course in the Course List grid.
2. Select Event in the Event List grid.
3. Select the Event Participant(s) in the Event Participant List grid.
3. Click the Comm button at the bottom of the grid.   
4. Enter the comments in the dialog opened and submit.    
    [Top&uarr;](#topics-covered)   
***
## Adding Assessment
1. Click on the MasterCourse link on the Course page.   
2. Select Master Course in the Master Course List grid.   
3. Select the Course in the Course List grid. 
4. Click the + button at the bottom of the Assessment List grid.
5. Enter the details on the dialog opened and click submit.   
    [Top&uarr;](#topics-covered)   
***
## Updating Assessment
1. Click on the MasterCourse link on the Course page.   
2. Select Master Course in the Master Course List grid.   
3. Select the Course in the Course List grid. 
4. Select the Assessment in the Assessment List grid.
5. Click the update (pencil) button at the bottom of the grid.
6. Modify the fields and click the save button at the bottom of the grid.   
    [Top&uarr;](#topics-covered)   
***
## Adding IndividualAssessment
1. Click on the MasterCourse link on the Course page.   
2. Select Master Course in the Master Course List grid.   
3. Select the Course in the Course List grid. 
4. Select the Assessment in the Assessment List grid.
There are two ways of adding the IndividualAssessment:
**Adding Record**  
Click the + button at the bottom of the IndividualAssessment List grid, enter the details on the dialog opened and click submit.
**Uploading IndividualAssessment from Assessment**   
Click the UIA button at the bottom of the Assessment List grid and enter the Individuals.   
    [Top&uarr;](#topics-covered)   
***
## Updating IndividualAssessment
1. Click on the MasterCourse link on the Course page.   
2. Select Master Course in the Master Course List grid.   
3. Select the Course in the Course List grid. 
4. Select the Assessment in the Assessment List grid.
5. Select the IndividualAssessment in the IndividualAssessment List grid.
6. Click the update (pencil) button at the bottom of the grid.
7. Modify the fields and click the save button at the bottom of the grid.   
    [Top&uarr;](#topics-covered)   
***
## Setting Assessment Date, Comments and Status for IndividualAssessment
1. Click on the MasterCourse link on the Course page.   
2. Select Master Course in the Master Course List grid.   
3. Select the Course in the Course List grid. 
4. Select the Assessment in the Assessment List grid.
5. Select the IndividualAssessment in the IndividualAssessment List grid.   
Assessment Date, Comments and Status can be set for IndividualAssessment by clicking the setAD, setComm and setStatus buttons respectively at the bottom of the grid and entering details in the dialog opened and clicking Submit.   
    [Top&uarr;](#topics-covered)   
***