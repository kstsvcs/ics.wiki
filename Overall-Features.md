#### [Top](#top)ics covered   
[Individual Module](#individual-module)   
[Donation Module](#donation-module)   
[Jivadaya Module](#jivadaya-module)   
[Congregation Module](#congregation-module)   
[Marriage Board](#marriage-board)   
[Kitchen Module](#kitchen-module)   

## [Individual Module](#individual-module)
ICS is a web based system to manage the various workflows involving the Temple, Congregation and Public/WellWisher ; all centered around the individual.   
Creating, Updating and Merging Individuals is facilitated through ICS.   
[Top&uarr;](#top)   
***
## [Donation Module](#donation-module)
Donations can be entered in the system by the receiver in the seva office, patron care devotees, donation executives, donation managers.   
   
**Donations can be accepted in two ways**   
   
**Online**: When the donor gives donaiton directly in the seva office (to the receiver with role 'Receiver' and icsRole 'ROLE_DUMMY'), donations are entered in the Donation table and a system generated receipt is issued. 80G is not applicable for cash payments.   
   
**Offline**: Receipt books are issued to collectors who collect donations. The receipt books along with donations are handed over to the receiver who makes the data entry. (In case of patron care collectors, the data entry may be done by the patron care devotees themselves). Dummy donations are created in donation_record table by users with role 'Donation Executive' and ics role 'ROLE_DONATION_EXECUTIVE' or users with role 'PatronCare' and ics role 'ROLE_PATRONCARE'. In case the PatronCare devotee is making a donation record entry, receipt book number and receipt number are mandatory fields. The receipt book can be generated through icsadmin user through ReceiptBook under 'ADVANCED' tab. Receipt is created for the donation record by the user with role ROLE_NVCC_ADMIN after which this dummy donation becomes visible to the user with role 'DonationManager' and icsRole 'ROLE_BACKOFFICE'. who matches the donor name and the donation is shifted from the donation_record to the donation table.   
   
As the donations are entered in Donation table, EDTR (E Daily Transaction Report) is populated which is in 'PENDING' state. After the data entry is done, at the end of the day the receiver marks the EDTR as 'SUBMITTED' through the Daily Transactions Report tab. The receipt books with donations are handed over to funds receiver in the accounts office. The funds receiver marks the EDTR as 'ACCEPTED' or 'REJECTED'. If it is rejected then the receiver marks it as 'PENDING' and tallies the entries. The Funds Depositor deposits the cash and cheques in the bank.   
   
Login with a user with role AccountsAdmin -> Expense Management tab -> Configurations -> Locks -> Set the DMS_EDTR lock to 'Yes' so that the receiver will not be able to enter any donations once he has submitted the EDTR for the day.   
[Top&uarr;](#top)   
***
## [Jivadaya Module](#jivadaya-module)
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
[Top&uarr;](#top)   
***
## [Congregation Module](#congregation-module)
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
[Top&uarr;](#top)   
***
## [Marriage Board](#marriage-board)
We at Marriage Board are Committed to Finding you the suitable Krishna Counscious Life partner to assist you in your Service to Their Lordships..   
   
**Roles Related to Marriage Board**   
   
ROLE_MB_CANDIDATE: The candidate who avails of the marriage board facility.   
ROLE_MB_MEMBER: Marriage board authority who can access the records assigned to him.   
ROLE_MB_SECRETARY: Marriage board authority who can access the records of the centre he belongs to.   
ROLE_MB_ADMIN: Marriage board authority who can access records of all centres.   
   
1. When a candidate registers in the marriage board, he/she is either approved or denied by the user with either the role MB Secretary or MB Admin.   
2. If approved, a mail is sent to the candidate with his/her login id and password.   
3. The candidate logs in with the id and password received and completes his/her profile and submits it to the marriage board.   
4. MB Secretary or MB Admin sees the profileStatus on the manage page as 'SUBMITTED' and views the profile and marks it as 'COMPLETE' or 'INCOMPLETE' or 'DUPLICATE' or 'REJECTED'. He/she may also delete the profile.   
5. If the profileStatus is 'INCOMPLETE', a mail is sent to the candidate and he/she has to login and complete his/her profile and submit it again.   
6. MB Secretary or MB Admin assigns the profile to marriage board authority.   
7. The marriage board authority suggests one or multiple prospects to the candidate. There is also an option to suggest the candidate to the prospect in the same process.   
8. When the candidate logs in, he/she can see the limited profile of the suggested prospect. He/she can either proceed or decline with reason.   
9. In case there is no prospect suggested, candidate can request for a prospect which the marriage board authority will provide.   
10. If the candidate proceeds with the suggested prospect, the marriage board authority sees the candidate request and either makes full profile of the prospect available or can decline the request.   
11. The candidate may choose to proceed with or decline the prospect. In case the candidate chooses to proceed, the same set of steps are repeated with the next candidateStatus values as 'BOY GIRL MEET', 'PARENTS MEET', 'PROPOSAL AGREED' and workflowStatus values as 'PROPOSED', 'BOYGIRLMEET', 'PARENTSMEET', 'PROPOSALAGREED', 'ANNOUNCE', 'MARRIEDTHRUMB'.   
   
**Inactivity Consequences**   
   
If a candidate registers with the marriage board and is provided with a login id and password, if he does not complete his profile within thirty days of receiving the login id and password, a reminder is sent to him/her after ten, twenty and twenty-eight days and finally if after thirty days the profileStatus of the record in the MbProfile domain is set to 'DELETED'.   
If a prospect is suggested to a candidate and he/she does not take any action within fifteen days, then a reminder is sent to him/her after five, ten and thirteen days and finally if no action is taken then the prospect is autodeclined with the candidateReason as 'No action taken by candidate within reasonable permissible time' after fifteen days. If the candidate proceeds with a prospect and the prospect does not take any action within fifteen days then a reminder is sent to him/her after five, ten and thirteen days and finally the candidate is autodeclined with the candidateReason of prospect as 'No action taken by prospect within reasonable permissible time'.   
   
**Reports**   
   
Reports are not displayed to the user with the role ROLE_MB_MEMBER.   
Users with the role ROLE_MB_SECRETARY can view all reports with the data of his centre.   
Users with the role ROLE_MB_ADMIN can view all reports with the data of all centres.   
   
**Personal Dashboard**   
   
'Pending Approvals' and 'Unassigned Candidates' grids are not displayed to the user with the role ROLE_MB_MEMBER. He can view all other grids. All grids display the records which are assigned to him.   
Users with the role ROLE_MB_SECRETARY can view all the grids with the data of his centre.   
Users with the role ROLE_MB_ADMIN can view all grids with the data of all centres.   
[Top&uarr;](#top)   
***
## [Kitchen Module](#kitchen-module)
1. Takes care of what, when, how and how much to cook.   
2. Recipes can be uploaded, edited, deleted and printed.   
3. A recipe can belong to one or many categories. A category can have multiple recipes.   
4. CRUD of categories can be done. Color codes can be assigned to categories.   
5. CRUD of items can be done by clicking on 'Item Management' tab.   
6. Menu Management:    
   
**a. _Meal_**   
* Takes care of when to cook.   
* Various meals are served in the temple at different times of the day - for ex. breakfast, lunch, dinner etc.   
* CRUD of meals can be done.   
   
**b. _Individual Category_**   
* Category of individuals having meals in the temple. For ex. Bramhacharis, Congreggation etc.   
* CRUD for Individual Category can be performed.   
* Schedule of the meals for individual categories can be added/modified.   
   
**c. _Consumption_**   
* Refers to the consumption of a particular item (for ex. khichadi) by an individual categroy. For ex., how much of khichadi is consumed by a bramhachari. Contributes towards deciding how much to cook.   
* Consumption is to be specified for each recipe by editing a recipe.   
* Consumption for individual categories can also be uploaded as a csv file through the same page.   
   
**d. _IndividualCategory MealCount_**   
* Contributes towards deciding how much to cook when.   
* Meal date, individual category, meal and number of persons for each individual category can be CRUD.   
   
**e. _Menu Chart_**   
* Takes care of what to cook on a particular date.   
* Menu Chart grid displays **weekly view**. Menu charts for any particular week, the current week, next week and previous week can be viewed.    
* **Items **for meals can be added for a particular date in a menu chart.   
* Menu chart for ekadashis will be highlighted with yellow background on the grid.   
* **Freehand cooking**: User  can add a recipe on the fly. This recipe can then be used to populate the menu chart sheet.   
* **Default extra items**: Create a menu chart with the date 11-11-1111. All the items addded to this menu chart sheet are the default extra items for all sheets.   
* **Reset Sheet**: A menu chart can be reset by clicking the reset button.   
* **Blank menu chart**s can be added from date to date.   
* **Meal Count**: This dialog displays the Individual categories, number of devotees for each Individual category, each item in the menu chart consumed by each Individual category and the total quantity of each item required to be cooked. The individual categories who take that particular meal on that day are displayed depending on the Meal Schedule mentioned earlier. Number of devotees for each individual category is to be entered. Item per devotee is displayed from the Consumption mentioned above. It is displayed as 0.1 by default if the consumption for the recipe for the individual category is not set. It can be modified on this dialog. The quantity for each individual category and the total quantity of each item is calculated depending on the values of number of devotees and item per devotee.   
* **Print Menu Chart**: The values in the Meal Count dialog mentioned above (except the consumption) for each meal along with the recipe of each item in the meals are displayed in the 'Print Menu Chart' dialog and printed on clicking the Print button on the dialog.   
* **Total Items**: 'Total count menu chart' dialog is displayed on clicking the 'Total Items' button which shows the total items and price per item required for each recipe in each meal for the menu chart. Total price for each meal and the grand total for the day are also displayed.
   
7. Reports:   
* **Consumption Report**: Consumption of each recipe by the specified individual category from the specified date to the specified date are displayed as the report result.   
* **Item Count Report**: Total quantity and total price of each item required and also the grand total price from the specified date to the specified date are displayed as the result of this report.   
[Top&uarr;](#top)   
***