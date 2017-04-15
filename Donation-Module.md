# Donation Module
## Purpose: 
To receive Laxmi
### Donations can be accepted in two ways:
1. Online: When the donor gives donaiton directly in the seva office (to the receiver). A system generated receipt is issued. 
2. Offline: Receipt books are issued to collectors who collect donations. The receipt books along with donations are handed over to receivers who make the data entry. (In case of patron care collectors, the data entry may be done by the patron care devotees themselves). As the donation entries are made, EDTR (E Daily Transaction Report) is generated which is in 'PENDING' state. After the data entry is done, at the end of the day the receiver marks the EDTR as 'SUBMITTED' through the Daily Transactions Report tab. The receipt books with donations are handed over to funds receiver in the accounts office. The funds receiver marks the EDTR as 'ACCEPTED' or 'REJECTED'. _If it is rejected then the receiver marks it as 'PENDING' and tallies the entries._ The Funds Depositor deposits the cash and cheques in the bank.

### Data entry for donations:
Dummy donations are created in **donation_record** table. The donor name is later matched and the donation is shifted from the **donation_record** to the **donation** table.

