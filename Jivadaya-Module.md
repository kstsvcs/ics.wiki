## Purpose : 
Issuing books to the distributors, ordering required books to vendors, managing book master and challan management.
***
## Process : 
Jivadaya Admin running the department create a new order. Then issue this order with/without any book by creating a challan in DRAFT state.Later adding required books to that challan and make it prepare and issue those books to the distributor. At last settle that challan with receiving due payment.
***
## Roles : 
Roles involved in this module -- 1. JDADMIN(ROLE_JIVADAYA_ADMIN) 2. Jivadaya Clerk(ROLE_JIVADAYA_CLERK) 3. Jivadaya User(ROLE_JIVADAYA_USER)   
***
## Jivadaya Configuration
1. Setup the application (https://github.com/kstsvcs/ics/wiki/Application-Setup).    
2. Go to IcsUser and create an individual.   
3. Go to role/gridlist page and assign the role JDADMIN to the created individual.   
4. Go to IcsUser and create an individual with legal name 'Jivadaya Collection'.   
5. Go to Language and create some languages with category='Jivadaya' and type='Book'.   
6. Login with the loginid of the individual to whom JDADMIN role is assigned.   
***
## New Supplier
When the NewSupplier button below Inward Invoice List in Inward Entry is clicked, the details are taken and new supplier is created with the role 'JivadayaSupplier'. Category of the role is 'System'.
***
## CRUD on Book Stock
CRUD can be done on Books and book stock through the Book Master tab.   
Book stock can also be uploaded in bulk.
***
## Placing order by book distributor
***
## Auto Followup   
If challan is not settled within 20 days, an email and sms is sent to the distributor.   
If challan is not settled within 30 days, an email and sms is sent to the counsellor of the distributor.   
If challan is not settled within 40 days, an email and sms is sent to the Jivadaya admins.   

***
## Campaign management   
CRU(D?) operations for campaign can be done from the Campaign Management tab.   
1. Create a campaign.   
2. To add challans to the campaign: From the challan management tab, select the challan to be added to the campaign and edit it. In the category field of the challan, enter the category of the campaign followed by space followed by fromDate of the campaign in dd-MM-yyyy format. For ex., if the category of the campaign is 'MSF' and fromDate is 11th Oct 2017, then in the category field of the challan enter 'MSF 11-10-2017' and save. The challan will be added to the campaign in the Campaign Management tab.   
3. Selecting the challan will display the expenses of the challan in the Expenses grid.
***
## Send Challan
1. Select a challan and click on the Send button below the Challan List grid on the challan management tab.   
2. If the distributor for the selected challan has the Individual role 'JivadayaDepartment', an invoice is created with the department = department in individualRole for the distributor and status = 'DRAFT'.
***