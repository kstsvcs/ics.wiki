Welcome to ICS!
This manual will assist you in using ICS for your requirements.   
The system user needs to first create an individual admin who will in turn create all other individuals.   
The roles required for access to various features will be granted to the created individuals by the system admin.  

# Individual Module 
## Creating Individual Admin and Assigning to Role
First we create an individual and then assign him to the role.   
System admin creates Individual Admin. The Individual Admin creates all other required individuals who are then assigned to respective roles by the system admin.   
1. Login as system admin.
2. Go to the Individual tab and click on the Create button.
3. Enter the details of the individual and click Create. The individual will be created.
4. Go to Role tab.
5. Select the role IndividualAdmin from the Role list 
6. Click on the AssignIndividual button at the bottom of the grid.
7. On the opened 'Add Role to Individual' dialog, enter the Individual created in step #3 above and Department and click the Assign button.
The individual will be assigned to the role IndividualAdmin and a login id will be given. The individual admin can use this login id and same password to create more individuals for all other modules.  
    [Top&uarr;](#topics-covered)   
***
## [Creating Individuals](#creating-individuals)
### By uploading csv file
* User with role Individual Admin can upload csv file for bulk creation of individuals through the individual/list page.
### Through UI
Click on Individual tab -> click Create button on the menu bar. Enter the details and click on the create button.
## [Update Individuals](#update-individuals)
### Through UI
Click on Individual tab -> Click on the legal name of the individual in the individual list grid. Click on the Edit button in the menu bar on the 'Show Individual' page. Modify the individual details and click the Update button.

## [Merge Individuals](#merge-individuals)
If a single individual has multiple records in the database, the records need to be merged to avoid further confusion and data repetition. Functionality available to users with the role Individual Admin.   
* Login as user with the role Individual Admin.
* Click on the Individual tab to go to the individual/list page.
* Click on the Merge button on the menu bar.
* Enter duplicate individual icsid and master individual icsid.
* Click on merge button.
Duplicate individual will be merged with the master individual and the duplicate individual will be deleted.

# Donation Module
## [Roles and Rights](#roles-and-rights)
### Donation Admin
Master data configuration, corrections in the donation, donation entry, donation record entry, convert donation record to donation, creating and linking donor, matching donor, issuing receipt books
### Donation Manager
Linking donation, matching donor   
### Individual Admin (Data Clean)
Pending DQ, Create Individual, Merge Individuals
### Receiver
Donation Entry, Donation Record creation, convert donation record to donation, Receipt book issuing
    [Top&uarr;](#topics-covered)   
***
## Creating Donation Admin by Individual Admin
1. Login as Individual Admin.
2. Click on Individual->Create.
3. Enter the required details and click the Create button.   
    [Top&uarr;](#topics-covered)   
***
## Assigning Individual to Donation Admin Role by System Admin
1. Login as system admin.
2. Select the role Donation Admin from the Role list 
3. Click on the AssignIndividual button at the bottom of the grid.
4. On the opened 'Add Role to Individual' dialog, enter the Individual created above and Department and click the Assign button.
The individual will be assigned to the role Donation Admin and a login id will be given. The donation admin can use this login id and same as password to access the Donation module.   
    [Top&uarr;](#topics-covered)   
***
## Creating Donation Manager and Receiver
Follow the same procedure as above to create Donation Manager and Receiver.
    [Top&uarr;](#topics-covered)   
***
## [Accepting Donations](#accepting-donations)
### Donations can be accepted in seven ways:
### [A. By walk-in donor](#a-by-walk-in-donor)
![Walk-in donors](https://cloudinary.com/console/media_library/asset/image/upload/Donation_Workflow_By_walk-in_donors.jpg "Walk-in donors")   
When the donor gives donation directly in the seva office (to the receiver with role 'Receiver' and icsRole 'ROLE_DUMMY'), donations are entered in the Donation table and a system generated receipt is issued. 80G is not applicable for cash payments.   
There may be multiple individuals present in the system with the same name. Also it may happen that the record of the donor in Individual table may already be present in ICS. Multiple records of the same donor with slight variations may also be present. Hence data cleaning is required. So we have to merge the individuals if they refer to the same person.
1. Login with the receiver role.
2. Search for the donor in Individuals.   
3. If more than one individual found with same details then merge the individuals and edit and modify the details if required.   
4. If individual exists, then on show individual page, click on the Donations tab to view previous donations of the individual. To enter the collector of the donation, ask the donor if he/she is in touch with any collector of previously given donations or who has inspired him/her to give this donation. If no, then Seva Office is the collector. Click on the Donation button on the navigation bar of the Show Individual page. Icsid of the donor will be automatically populated on the Donation Entry page.
5. If individual does not exist, go to the Donation Entry page.   
6. Accept the donation from the donor.   
7. Enter the donation details and create donation.   
8. Give receipt to the donor.   
    [Top&uarr;](#topics-covered)   
### [B. Collected by collector](#b-collected-by-collector)    
Receipt books are issued to collectors who collect donations for the temple. Devotees who collect donations are assigned the role 'Collector'. After collecting donations, the receipt books along with donations are handed over by the collector to the receiver who makes the data entry. (In case of patron care collectors, the data entry may be done by the patron care devotees themselves). Dummy donations are created in **donation_record** table by users with role 'Donation Executive' and ics role 'ROLE_DONATION_EXECUTIVE' or users with role 'PatronCare' and ics role 'ROLE_PATRONCARE'. In case the PatronCare devotee is making a donation record entry, receipt book number and receipt number are mandatory fields. The receipt book can be generated through icsadmin user through ReceiptBook under 'ADVANCED' tab. _Receipt is created for the donation record by the user with role ROLE_NVCC_ADMIN after which this dummy donation becomes visible to the user with role 'DonationManager' and icsRole 'ROLE_BACKOFFICE'._ who matches the  donor name and the donation is shifted from the **donation_record** to the **donation** table.   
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
### [E. By Donation Executive or Patron Care](#e-by-donation-executive-patron-care)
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
### [F. ECS Donations](#f-ecs-donations)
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
### [G. Hundi Collection](#g-hundi-collection)
If in the donation collected by collector, the donor information is insufficient and donation amount is less, then the donation is marked as Hundi Collection.   
    [Top&uarr;](#topics-covered)   
***
## [Issuing Receipt to walk-in donor](#issuing-receipt-to-walk-in-donor)
80G receipt is not issued for cash donations.   
It is issued for cheque / card / RTGS / online transfer donations which are above Rs. 1000.   
There are two types of stationary in the seva office. One is for printing the 80G receipt and another for non-80G receipt.   

   
**For printing the donation receipt:**    
1. Open the donation for which receipt is to be printed by clicking on the donation id on the Donation List or Gridlist page.
2. For printing 80G receipt, insert the stationary for 80G receipt in the printer and click on the PrintReceipt button.
3. For printing non-80G receipt, insert the stationary for non-80G receipt in the printer and click on the PrintReceipt button.
4. In case a donor misplaces 80G receipt and wants it again, insert the stationary for non-80G receipt in the printer and click on the RePrintTaxReceipt button.   
    [Top&uarr;](#topics-covered)   
***
## [Reports](#reports)
Daily Transaction Report is the report which gives the details of funds received by a receiver in a given date range.
1. Go to Reports tab.
2. Click on 'Daily Transaction Report' link.
3. On the 'Daily Transaction Report' page, enter the details and click Report.   
    [Top&uarr;](#topics-covered)   
***
## [Receipt Book Management](#receipt-book-management)
### [Creation](#creation)
1. Login as Donation Admin
2. Click on Advanced tab, then click on ReceiptBookMaster link under 'Master Data Management' in the left menu. 'ReceiptBook List' page will be displayed.
3. Click on the 'New ReceiptBook Bulk' button on the menu bar. Enter the details (for ex., Category = 'PatronCare', Book Series = 'A', Book Serial Number = 1, Starting Receipt Number = 1, Num Pages = 25, Last Book Serial Number = 10, Status = 'Blank') and click on Create button.
(Bulk donation entry is not possible if number of receipts on the receipt book > 25).   
    [Top&uarr;](#topics-covered)   

### [Issue](#issue)   
1. Login as Donation Admin   
2. Click on 'Receipt Book' tab, then click on the 'Issue ReceiptBook' link on the navigation bar.   
3. On the 'Issue ReceiptBook' page, enter the details and click on 'Issue'.   
    [Top&uarr;](#topics-covered)   

### [Return](#return)
1. Login as Donation Admin   
2. Click on 'Receipt Book' tab, then click on the Receipt Book name which is to be returned in the grid.
3. On the 'Return ReceiptBookIssued' page, change the status to appropriate value, enter the other details and click Update.   
    [Top&uarr;](#topics-covered)   

### [QuickReturn](#quickreturn)   
1. Login as Donation Admin   
2. Click on 'Receipt Book' tab, then click on the QuickReturn link in the navigation bar.
3. On the 'Return Receipt Book' dialog, enter the details and click Return.   
    [Top&uarr;](#topics-covered)   

### [Data Entry](#data-entry)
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
## [Returning a Receipt Book](#returning-a-receipt-book)
When a collector comes with the collection to the seva office and wants to return the receipt book, the receiver clicks on the QuickReturn button, enters details and clicks on the Return button.   
The receiptBookIssued status becomes SUBMITTED.   
In case there is no collection then the receiptBook status becomes BLANK. The receipt book can be re issued to another collector. If there is some collection then the receiptBook status becomes RETURNED.   
Two copies of the acknowledgement are printed out of which one is signed and given to the collector and signature of the collector is taken on the other and kept in the seva office.    
The donations are entered on the Bulk Donation page. The AutoReturn check box is checked.   
   
If the collector wants to deposit some collection and receipts in the seva office and wants to take the receipt book back for further collection, then the donations are entered on the Bulk Donation page with the AutoReturn check box unchecked.   
    [Top&uarr;](#topics-covered)   
***
## [Creating Scheme](#creating-scheme)
1. Login with a user with role DonationAdmin.
2. Click on the Donation tab and click on 'Scheme List' button in the navigation bar.
3. On the scheme list page, click on + button at the bottom of the Schemes grid.
4. Enter the details and click on save button.   
    [Top&uarr;](#topics-covered)   
***