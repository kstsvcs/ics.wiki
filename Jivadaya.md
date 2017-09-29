## New Supplier
When the NewSupplier button below Inward Invoice List in Inward Entry is clicked, the details are taken and new supplier is created with the role 'JivadayaSupplier'. Category of the role is 'System'.
***
## Exchange books by distributor
When Exchange button below the Inward Invoice List in Inward Entry is clicked, distributor details are taken and a new invoice is created with status = 'DRAFT'. The user can then select the invoice and add line items for the books returned. When the invoice is prepared (status = 'PREPARED'), the stock is increased.
***
## AckPay
In challan management, when the AckPay button below the challan list grid is clicked, a donation record is created and print receipt is displayed.
***
## Auto Followup   
If challan is not settled within 20 days, an email and sms is sent to the distributor.   
If challan is not settled within 30 days, an email and sms is sent to the counsellor of the distributor.   
If challan is not settled within 40 days, an email and sms is sent to the Jivadaya admins.   

***
## Campaign management   
CRU(D?) operations for campaign can be done from the Campaign Management tab.   
1. Create a campaign.   
2. To add challans to the campaign: From the challan management tab, select the challan to be added to the campaign and edit it. In the category field of the challan, enter the name of the campaign and save. The challan will be added to the campaign in the Campaign Management tab.   
3. Selecting the challan will display the expenses of the challan in the Expenses grid.
***
## Send Challan
1. Select a challan and click on the Send button below the Challan List grid on the challan management tab.   
2. If the distributor for the selected challan has the Individual role 'JivadayaDepartment', an invoice is created with the department = department in individualRole for the distributor and status = 'DRAFT'.
***
## Challan Management
Expenses gridlist is removed and Donation Record gridlist is added.
***
## Order Management
New book order - distributor can now be searched on contact number also.
***
## Reports
FollowUp Report added.
***