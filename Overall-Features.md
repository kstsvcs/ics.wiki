## Donation Module
Donations can be entered in the system by the receiver in the seva office, patron care devotees, donation executives, donation managers.   
### Donations can be accepted in two ways   
**Online**: When the donor gives donaiton directly in the seva office (to the receiver with role 'Receiver' and icsRole 'ROLE_DUMMY'), donations are entered in the Donation table and a system generated receipt is issued. 80G is not applicable for cash payments.   
   
**Offline**: Receipt books are issued to collectors who collect donations. The receipt books along with donations are handed over to the receiver who makes the data entry. (In case of patron care collectors, the data entry may be done by the patron care devotees themselves). Dummy donations are created in donation_record table by users with role 'Donation Executive' and ics role 'ROLE_DONATION_EXECUTIVE' or users with role 'PatronCare' and ics role 'ROLE_PATRONCARE'. In case the PatronCare devotee is making a donation record entry, receipt book number and receipt number are mandatory fields. The receipt book can be generated through icsadmin user through ReceiptBook under 'ADVANCED' tab. Receipt is created for the donation record by the user with role ROLE_NVCC_ADMIN after which this dummy donation becomes visible to the user with role 'DonationManager' and icsRole 'ROLE_BACKOFFICE'. who matches the donor name and the donation is shifted from the donation_record to the donation table.   
   
As the donations are entered in Donation table, EDTR (E Daily Transaction Report) is populated which is in 'PENDING' state. After the data entry is done, at the end of the day the receiver marks the EDTR as 'SUBMITTED' through the Daily Transactions Report tab. The receipt books with donations are handed over to funds receiver in the accounts office. The funds receiver marks the EDTR as 'ACCEPTED' or 'REJECTED'. If it is rejected then the receiver marks it as 'PENDING' and tallies the entries. The Funds Depositor deposits the cash and cheques in the bank.   
   
Login with a user with role AccountsAdmin -> Expense Management tab -> Configurations -> Locks -> Set the DMS_EDTR lock to 'Yes' so that the receiver will not be able to enter any donations once he has submitted the EDTR for the day.   
***
## Jivadaya Module

