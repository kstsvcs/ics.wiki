**Laxmi is accepted by jivdaya in two ways - **
1.  As a donation(through ackpay button) -- Here one can also issue books and settle the challan against this donation afterwards. If somebody settle a challan against donation then that amount will be deducted from donation amount and is shown as consumed in AckPay table and will also available amount in that donation. Total donation amount is transefrred to account office irrespective of no of transaction(settlement of challan) on that donation amount
2.  As a payment against a challan(through pay button) - This payment one can provide against a challan of some issuing books either by part payment(paying total amount in installment) or whole amount at a time at the time of settling the challan.

 Ultimately all laxmi is deposited at account office from the both ways mentioned above.In case dept required laxmi ,they approach account office.

**Sync ackPay(donation) and donation record :---**
 When Jivdaya accept a donation(using Ackpay button),it creates a entry in donationRecord domain,but when accept Laxmi against a challan(either in partpayment(through pay button) or at the time of settlement), then it create a entry in paymentReference domain first,the creates a entry in donationRecord domain. This two domain is referenced by rno,rbno of donationrecord domain with ref of PaymentReference domain.
 So, if somebody pay some amount against a challan and mistakenly the entered amount is wrong, amount modification is required. But this modification should reflect in both place in paymentReference domain as well as donatioRecord.This modification is allowed to JIVADAYA ADMIN untill the receiptReceivedStatus of donation record is NOTGENERATED that means before accepting that amount by the account office.
To modify amount one can use any one of the two tables in challan management page -a)Payment(s) table or b)ACK Payment(s) table.

Steps - 
 edit the record from a table -> change the amount and save


Note :+1: another way to change the amount is by approaching ACC ADMIN.



                                           