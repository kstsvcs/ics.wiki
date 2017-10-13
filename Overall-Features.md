## Individual Module
ICS is a web based system to manage the various workflows involving the Temple, Congregation and Public/WellWisher ; all centered around the individual.   
Creating, Updating and Merging Individuals is facilitated through ICS.
***
## Donation Module
Donations can be entered in the system by the receiver in the seva office, patron care devotees, donation executives, donation managers.   
   
**Donations can be accepted in two ways**   
   
**Online**: When the donor gives donaiton directly in the seva office (to the receiver with role 'Receiver' and icsRole 'ROLE_DUMMY'), donations are entered in the Donation table and a system generated receipt is issued. 80G is not applicable for cash payments.   
   
**Offline**: Receipt books are issued to collectors who collect donations. The receipt books along with donations are handed over to the receiver who makes the data entry. (In case of patron care collectors, the data entry may be done by the patron care devotees themselves). Dummy donations are created in donation_record table by users with role 'Donation Executive' and ics role 'ROLE_DONATION_EXECUTIVE' or users with role 'PatronCare' and ics role 'ROLE_PATRONCARE'. In case the PatronCare devotee is making a donation record entry, receipt book number and receipt number are mandatory fields. The receipt book can be generated through icsadmin user through ReceiptBook under 'ADVANCED' tab. Receipt is created for the donation record by the user with role ROLE_NVCC_ADMIN after which this dummy donation becomes visible to the user with role 'DonationManager' and icsRole 'ROLE_BACKOFFICE'. who matches the donor name and the donation is shifted from the donation_record to the donation table.   
   
As the donations are entered in Donation table, EDTR (E Daily Transaction Report) is populated which is in 'PENDING' state. After the data entry is done, at the end of the day the receiver marks the EDTR as 'SUBMITTED' through the Daily Transactions Report tab. The receipt books with donations are handed over to funds receiver in the accounts office. The funds receiver marks the EDTR as 'ACCEPTED' or 'REJECTED'. If it is rejected then the receiver marks it as 'PENDING' and tallies the entries. The Funds Depositor deposits the cash and cheques in the bank.   
   
Login with a user with role AccountsAdmin -> Expense Management tab -> Configurations -> Locks -> Set the DMS_EDTR lock to 'Yes' so that the receiver will not be able to enter any donations once he has submitted the EDTR for the day.   
***
## Jivadaya Module
1. Individuals can be searched and viewed from the Individual tab.    
2. Books and stock can be added from the Book Master tab.   
3. Inward Entry tab offers the facility to make entries of the invoice of books bought from supplier and books returned by book distributor. New suppliers can be added, Payments for the invoice can be made and status of inward challan can be changed to 'PREPARED' from 'DRAFT' through this tab.   
4. Book Order can be entered through the Order Management tab. Issuing the order creates a challan (outward) with status = 'DRAFT' for the order. The status of the order will be changed to 'Fulfilled'. QuickIssue will create a challan with status = 'PREPARED'. QuickIssueAndSettle will create a challan with status = 'PREPARED' and settle the payment. Process will set the status to ''In-Progress'.   
5. Challan Management tab lists all the outward challans with the challan line items, payments and donation records for each challan. Cancel, Prepare, Pay, AckPay, Settle, Entering Team, Print, Export, Creating new order for unsettled challan, PrintBill and Send functionalities are taken care of in this tab.   
Send functionality sends the challan to another department. If the distributor for the selected challan has the Individual role 'JivadayaDepartment', an invoice is created with the department = department in individualRole for the distributor and status = 'DRAFT'.   
6. Campaign Management tab facilitates to do CRUD operations for campaigns. Entering the category of the campaign followed by date in the dd-MM-yyyy format in the category field of the challan adds the challan to the campaign. CRUD operations for Expenses can be done for the campaigns.   
7. Auto Followup:   
If challan is not settled within 20 days, an email and sms is sent to the distributor.   
If challan is not settled within 30 days, an email and sms is sent to the counsellor of the distributor.   
If challan is not settled within 40 days, an email and sms is sent to the Jivadaya admins.   
8. Reports: Reports are available in the Reports tab.
***
## Congregation Module
1. User with role CongregationCounselorAdmin can mark a devotee as Counsellor.   
2. Adding a counsellee by the counsellor adds the counsellee in the DQ Pending List.   
3. The counsellee gets added to the list of counsellees of the counsellor when a user with the roles data clean and nvcc admin approves.   
4. Counsellor has the facilities to:   
a. Mark counsellee as secretary, donation coordinator, updating counsellee information, deleting a counsellee.   
b. Maintain local contacts.   
c. Do CRUD operations on Course. Prerequisites of the course can be added. Individuals participating in the course can be added. Facility is provided for sending SMS, Email to the selected participants. Participants can be marked absent. Payments made by the course participants can be entered. Export facility for the courses is also available.   
d. Do CRUD operations on Seva. Individuals doing the seva can be added. Facility is provided for sending SMS, Email to the selected individuals. Seva list and IndividualSeva lists can be exported.   
e. Do CRUD operations on Event.  
**Counsellee Meet can be added as an event by clicking on the 'Counsellee Meet' button and entering the details on the dialog and clicking on create button. All counsellees can be added to this event by checking the 'Add all counsellees to this event' check box. The counsellees not to be invited can later be deleted from the grid.**   
Event participants can be added. SMS, email can be sent to selected / all event participants. The event participants can be marked Invited, Confirmed, Apologies, Attended, Absent. Comments can be updated. Details of the events can be added. Event participant list can be exported.   
***
## Marriage Board
We at Marriage Board are Committed to Finding you the suitable Krishna Counscious Life partner to assist you in your Service to Their Lordships..   
   
**Roles Related to Marriage Board**   
ROLE_MB_CANDIDATE: The candidate who avails of the marriage board facility.   
ROLE_MB_MEMBER: Marriage board authority who can access the records assigned to him.   
ROLE_MB_SECRETARY: Marriage board authority who can access the records of the centre he belongs to.   
ROLE_MB_ADMIN: Marriage board authority who can access records of all centres.   
***