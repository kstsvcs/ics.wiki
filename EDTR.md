#### [Top](#top)ics covered
I. Purpose   
II. Overview   
III. Roles and Rights   
IV. Configuration   
--Creating users   
--Lock   
V. Usage   
--Receiver   
--Funds Receiver   
--Funds Depositor   
VI. FAQs
***
## I. Purpose
The process by which the Laxmi collected for the day is verified with the denominations and daily transaction report for each receiver and is deposited in the bank.   
***   
## II. Overview
The users with the roles 'Receiver', 'Funds Receiver' and 'Funds Depositor' are involved.   
EDTR gets automatically populated as donations are entered. The EDTR is initially in PENDING state. At the end of the day, the receiver marks the EDTR as 'SUBMITTED'. The receiver takes the print out of EDTR and hands it over to the funds receiver in the accounts office along with the Laxmi received for the day. The Funds receiver checks the total Laxmi against the entries in the EDTR and marks the EDTR as 'ACCEPTED' or 'REJECTED'. If the EDTR is ACCEPTED then the Laxmi is handed over to the funds depositor who deposits it in the bank.       
***   
## III. Roles and Rights
### Receiver   
Accepts the donations from donors and collections from collectors in the seva office.
Rights and Responsibilites: Donation Entry, Donation Record creation, convert donation record to donation, Receipt book issuing   
### FundsReceiver   
Renders services in the accounts office   
Rights and Responsibilites: (Accepts the Laxmi and cheques from seva office,) Accept/Reject EDTR(, hands over the Laxmi and cheques to Funds Depositor)   
### FundsDepositor   
Rights and Responsibilites: (Deposits Laxmi and cheques to the bank,) Enters acknowlegdment number given by the bank in the system   
***   
## IV. Configuration   
### Creating users   
1. Login as system admin.   
2. Create an individual from the Individual tab.   
3. From ROLE tab, select the role 'Receiver' in the Roles grid.   
4. Click on the AssignIndividual button at the bottom of the grid.   
5. On the 'Add Role to Individual' dialog, enter the individual name created in #2 above in the Individual field.   
6. Similarly create more individuals and assign them to the roles  'FundsREceiver' and 'FundsDepositer' respectively.   
   
### Lock
Set the lock so that the receiver will not be able to enter any donations once he has submitted the EDTR for the day.   
1. Login with a user with role AccountsAdmin.   
2. Got to Expense Management tab -> Configurations -> Locks.  
3. Set the DMS_EDTR lock to 'Yes'.   
*** 
## V. Usage
### Receiver
1. As the donations are entered in Donation table, EDTR (E Daily Transaction Report) gets automatically populated which is in 'PENDING' state.   
2. Go to ETRD tab -> Pending DTR. Denominations are entered for the EDTR by clicking on Denomination button at the bottom of the Batch List grid.    
3. After the data entry is done, at the end of the day the user with the role 'receiver' marks the EDTR as 'SUBMITTED' through the Daily Transactions Report tab.   
4. The receipt books with donations (cash and cheque) and a print outs of the EDTR and denomination are taken through report are handed over by each receiver to user with the role 'funds receiver' in the accounts office.   
   
### Funds Receiver
1. The funds receiver in the accounts office cross checks the sum of the Laxmi and denominations and entries in the EDTR for each receiver.   
2. The funds receiver marks the EDTR as 'ACCEPTED' or 'REJECTED' based on if the sum of the Laxmi matches with the denominations and entries in the EDTR or not. _If it is rejected then the receiver marks it as 'PENDING' and tallies the entries._   
3. If the EDTR is ACCEPTED then the funds receiver segregates the Laxmi according to the cost centers.   
4. The Laxmi is handed over to the user with the role 'funds depositor'.   

### Funds Depositor
1. The funds depositor deposits the Laxmi to different bank accounts according to the collections of different cost centers.   
For VOICE, the Laxmi is deposited in the common VOICE account in the bank and distributed next month to each cost center as their budget according to the donations received by each cost center.   
*** 
## VI. FAQs
1. What if the EDTR is marked REJECTED by the funds receiver?   
-> The receiver marks the EDTR as 'PENDING' and tallies the entries with the Laxmi received. He then makes the necessary corrections and again marks the EDTR as 'SUBMITTED'.    
*** 