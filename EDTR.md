## Purpose
The process by which the Laxmi collected for the day is deposited in the bank.   
***   
## Overview
The users with the roles 'Receiver', 'Funds Receiver' and 'Funds Depositor' are involved.   
1. As the donations are entered in Donation table, EDTR (E Daily Transaction Report) gets automatically populated which is in 'PENDING' state.   
2. After the data entry is done, at the end of the day the user with the role 'receiver' marks the EDTR as 'SUBMITTED' through the Daily Transactions Report tab.   
3. The receipt books with donations and a print out of the EDTR taken through report are handed over by the receiver to user with the role 'funds receiver' in the accounts office.   
4. Each receiver bundles his own cash and cheque collection and hands over to the funds receiver in the accounts office who cross checks the sum of the Laxmi and entries in the EDTR.   
5. The funds receiver marks the EDTR as 'ACCEPTED' or 'REJECTED' based on if the sum of the Laxmi matches with the entries in the EDTR or not. _If it is rejected then the receiver marks it as 'PENDING' and tallies the entries._ If the EDTR is ACCEPTED then the funds receiver segregates the Laxmi according to the cost centers.   
6. The Laxmi is handed over to the user with the role 'funds depositor' who deposits it to different bank accounts according to the collections of different cost centers.   
For VOICE, the Laxmi is deposited in the common VOICE account in the bank and distributed next month to each cost center as their budget according to the donations received by each cost center.   
   
Login with a user with role AccountsAdmin -> Expense Management tab -> Configurations -> Locks -> Set the DMS_EDTR lock to 'Yes' so that the receiver will not be able to enter any donations once he has submitted the EDTR for the day.   

    <div align="right"> [Top&uarr;](#topics-covered) </div>   
    
***   
## Configuration   
### Creating users   
1. Login as system admin.   
2. Create an individual from the Individual tab.   
3. From ROLE tab, select the role 'Receiver' in the Roles grid.   
4. Click on the AssignIndividual button at the bottom of the grid.   
5. On the 'Add Role to Individual' dialog, enter the individual name created in #2 above in the Individual field.   
6. Select the Centre and Department and click the Assign button. Login id will be assigned to the individual.        
7. Similarly create five more individuals and assign them to the roles  'FundsREceiver' and 'FundsDepositer' respectively.   

### Lock
1. Login with a user with role AccountsAdmin.   
2. Got to Expense Management tab -> Configurations -> Locks.  
3. Set the DMS_EDTR lock to 'Yes' so that the receiver will not be able to enter any donations once he has submitted the EDTR for the day.   
    <div align="right"> [Top&uarr;](#topics-covered) </div>   
    
*** 