### F. ECS Donations
Donations can be given via ecs by the donors. Accepting ecs donations is done by the following process:
#### Creating department
1. Login as system admin.
2. On the Centre page, select the centre and add department and assign cost center to it for which ECS donations are to be accepted.
***
#### Creating individual admin and assigning role
1. Login as system admin.  
2. Create an individual.
3. On the role/gridlist page, select the role IndividualAdmin and assign the created individual to it with the department created above. 
***
#### Creating user for ecs donations
1. Login as Individual Admin created above.
2. Create an individual 
***
#### Assigning roles for ecs donations
1. Login as system admin.
2. Assign the roles 'Donation Executive' and 'ReceiverECS' from role/gridlist page to the individual created above with department to which the scheme belongs against which ecs donations are to be accepted.   
***
#### [Associating scheme and commitment to the ecs donor](#associating-scheme-and-commitment-to-the-ecs-donor)
1. Login as the above user and from Search page, serach for the ecs donor and click on the legal name to go to the individual/show page.   
2. Click the AssociateScheme link.   
3. Enter the details. Do not select Centre. The most important field is ConsumerNo ie a unique identifier that is used later in many steps. It is returned by the bank when the ECS form is submitted to the bank. Click Create.
4. Go to the Show Individual page and check if the just created Scheme Membership is displayed in the SchemeMembership List grid in the SchemeMemberships tab.   
5. Click on the commitment tab and add the record in the Commitment List grid with ECSMandate as the Consumer Number mentioned in #3 above. Save.   
***
#### [Uploading ECS Donations](#uploading-ecs-donations)
1. Go to the 'Upload ECS Donations' tab and browse the csv file with the columns 'Consumer code', 'TPSL Transaction ID', 	'Customer Name', 'Amount', 'Date', 'Reason Code', 'Reason description'.   
_Sample data: 1234,1629914037,ECS Donor,2200,20170912,,_   
TPSL Transaction ID is returned by the bank for each transaction.   
Click on 'Process Data' and click Ok on the confirmation dialog.   
2. 'Processing DonationRecord' page will be displayed. If the data under Details column in the table is displayed on a white background, then click on 'Upload Data'. Else correct the data in the csv file according to the message in the data under Details column and upload the file again.   
3. DonationRecord Upload Message will be displayed. If file is uploaded successfully, 'DonationRecord List' link can be clicked to view the donation record and 'CREATE DONATION' link can be clicked to convert the donation record into a donation.   
***