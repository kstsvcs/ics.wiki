#### [Top](#top)ics covered   
[Purpose](#purpose)   
[Roles](#roles)  
[Structure](#structure)   
[Creating Cost Category and Cost Center](#creating-cost-category-and-cost-center)   
[Creating Users](#creating-users)   
[Processes](#processes)   
--[EAR Process](#ear-process)   
--[ERR Process](#err-process)   
[Bouncing a Voucher](#bouncing-a-voucher)   
[Processing FMA](#processing-fma)   
[Budgeting](#budgeting)   
--[Types of Budgets](#types-of-budgets)   
--[Process](#process)   
[Data Model](#data-model)   
***
## [Purpose](#purpose)   
To manage expenses across various departments of the temple.   
[Top&uarr;](#top)   
***
## [Roles](#roles)   
* HOD(Cost Center Owner): HOD running the department raises EAR (Expense Approval Request).   
* VH(Cost Group Owner): Vertical Head approves / rejects the EAR. Cost category owner creates vertical head.   
* CostCategoryOwner: Configure all cost centers under a cost category.   
* Accounts Admin: Create new cost center.   
* Finance Head: configure everything for all cost categories.   
* HR Manager: Handling human resource issues, assign FMA, managing employees like leave record, payment issues etc.   
[Top&uarr;](#top)   
***   
## [Structure](#structure)   

>                                                   Center(Temple)
>                      ____________________________________|_______________________________
>                     /                                    |                               \
>                 Cost Category1                    Cost Category2                  Cost Category3
>               /  .... | ..     \                   / ........ \                  / .... | ..... \
>             cc1      cc2       cc3               cc1         cc2               cc1    cc2      cc3
>              ^ \      /           ^                ^            ^                ^      ^        ^
>              | Cost Center Group   |               |            |                |      |        |
>         department1  ......... department3      department1 ...dept2          dept1 .. dept2 ...dept3  
>             |            ...        |              |      ....  |               |   ...  |     ..  |
>              \          |          /                \          /                 \       |        /  
>                   Center(Temple)                    Center(Temple)                 Center(Temple)                 
>     **cc -> cost centre   
   
* Cost Category: Typically a bank account is related to every cost category   
* Cost Center: Typically refers to department. Every cost center / department has a Head of Department (HOD) who raises Expense Approval Request (EAR) for any expense. The EAR has to be approved by Vertical Head (VH). Vertical head is a person who has one or more departments under him.   
Cost centers are of three types:   
1. Cost center - Yearly budget is allocated. Budget does not depend on donations.   
2. Profit center - Yearly budget is not allocated. Budget depends on donations received by that center.   
3. Service center - Provides services to other departments. Ex. Kitchen, Vehicle etc. Can collect Laxmi for ex. by sale of prasadam, books etc. Budget does not vary according to the collection. The collected Laxmi goes to the central pool. Budget is allocated irrespective of collection.   
**A Cost Center is first created in Tally and then in ICS.**   
[Top&uarr;](#top)   
***
## [Creating Cost Category and Cost Center](#creating-cost-category-and-cost-center)   
1. Login with a user with role AccountsAdmin.   
2. Go to 'Cost Center' tab and click on the 'CostCategory List' button on the menu bar.   
3. Click on 'New CostCategory' button and create a new cost category.   
4. Go to 'Cost Center' tab and click on the 'New CostCenter' button on the menu bar.   
5. Fill in the details and create a cost center.     
Department and Scheme with the same name as newly created cost center will also be created automatically.    
    [Top&uarr;](#topics-covered)   
***   
## [Creating Users](#creating-users)   
1. Login with the role System Admin.   
2. Create the following individuals: Vertical head (cost group owner), cost category owner, cost center owner, voucher entry person / accounts user.   
3. Go to Roles tab and assign the users to the roles as follows:   
Vertical head (cost group owner) - CostGroupOwner   
Cost Category Owner - CostCategoryOwner   
Cost Center Owner - CostCenterOwner   
Voucher Entry Person / Accounts User - VoucherEntry and AccountsUser   
4. Login as Cost Category Owner.   
5. Go to Expense Management.   
6. Click on the 'VerticalHead/Department' link.   
7. Click on the 'NewVertical' button at the bottom of the List of Verticals grid.   
8. Enter the details on the opened dialog and click Submit.   
## [Processes](#processes)   
Following is the procedure to get the expense for a department approved:   
### [EAR Process](#ear-process)   
HOD of the department raises **EAR (Expense Approval Request)**. Vertical Head gets sms and email from EMS about the EAR. VH approves / rejects the EAR. The HOD gets sms and email about the approval/rejection of the EAR. If the EAR is approved and advance payment is required, the HOD goes to the accounts office. The accounts user checks if the EAR is approved. If advance is required, then he/she prepares a voucher and takes signature of the HOD on it and issues the cash/cheque. The vendor is approached by the HOD and the expense is made.    
**Raising the EAR by HOD**   
1. Login as HOD.   
2. Go to Expense Management -> Expense Approval -> Raise New Request.   
3. Enter the details and click Submit.   
**EAR Approval/Rejection by Vertical Head**   
1. Login as Vertical Head.   
2. Go to Expense Management -> Expense Approval -> Submitted Requests.   
3. Click on the EAR under consideration.   
4. Click on Approve/Reject/Escalate.   
**If EAR approved and advance required, then issuing advance by accounts user**   
1. Login as accounts user + voucher entry user.   
2. Go to Expense Management -> Advance.   
3. In the Expense Management grid, select the relevant EAR with status = 'APPROVED_REQUEST' and click on Advance button at the bottom of the grid.   
4. Enter the required details on the opened Expense Advance dialog and click Submit.   
5. Print the voucher and take signature of HOD on it.   
6. Issue the Laxmi to the HOD.   
7. Go to Voucher page and mark the voucher as 'Collected'.   
8. Make entry in Tally.   
8. On Voucher page select the voucher and mark it as 'Entered'.   
### [ERR Process](#err-process)   
After purchase is made, the HOD fills the details of every bill in the system and raises ERR. Vertical head gets sms and email about ERR. VH then approves/rejects the ERR. If ERR is approved, the HOD goes to the accounts office with the bills and remaining Laxmi and submits it. The accounts user checks if the ERR is approved by the VH. If approved, he/she accepts the bills and remaining Laxmi and settles the ERR if no more Laxmi is required for the remaining payment. If more Laxmi is required by online transfer, then online transfer is made to the vendor, voucher is made and got signed by the HOD and ERR is marked as settled. If more Laxmi is required by cheque, then cheque is prepared and when marked as ready, the HOD gets intimation and goes to the accounts office to collect the cheque. A voucher is made and got signed by the HOD and cheque is handed over to the HOD. HOD then hands over the cheque to the vendor.    
**Filling Settlement form by the HOD**   
1. Login as HOD.   
2. Go to Expense Management -> Expense Reimbursement -> File Report.   
3. Select the number of items in the settlement form to be the nearest value which is more than or equal to the number of receipts to be entered.   
4. Select the EAR from the Approved Expense list and click the Settle button at the bottom of the grid.   
5. On the Expense Reimbursement form, enter the details of the bills and click Submit.   
**ERR Approval/Rejection by Vertical Head**   
1. Login as Vertical Head.   
2. Go to Expense Reimbursement -> Submitted Reports.   
3. Click on the ERR under consideration.   
4. Click on Approve/Reject/Escalate and click Submit.   
**Further process by accounts user if ERR approved**   
1. Login as accounts user + voucher entry user.   
2. Go to Expense Management -> Settle.   
3. In the Expense Management grid, select the relevant ERR with status = 'APPROVED_REQUEST'.   
**If all payment is done by advance**   
4. Accept the bills from the HOD and in the Expense Item(s) for Expense grid, select the item and create voucher.    
5. On the voucher page, select the voucher, print it and sign it and give one copy to the HOD.   
6. On the voucher page, select the voucher and mark as Collected.   
7. Make entry in Tally and on the voucher page, select the voucher and mark as Entered.   
8. On the Expense List grid, select the ERR and Mark Settled.   
**If balance payment is pending**   
4. Accept the bills from the HOD and in the Expense Item(s) for Expense grid, select the item and create voucher.    
5. When the cheque is ready, select the voucher and mark it as Ready.   
6. When the HOD comes to collect the cheque, on the voucher page, select the voucher, print it and sign it and give one copy to the HOD.   
7. On the voucher page, select the voucher and mark as Collected.   
8. Make entry in Tally and on the voucher page, select the voucher and mark as Entered.   
9. On the Expense List grid, select the ERR and Mark Settled.   
[Top&uarr;](#top)   
***   
## [Bouncing a Voucher](#bouncing-a-voucher)   
A voucher can be bounced by a user with the role Accounts Admin by selecting a voucher from the grid and clicking on the Bounce button.   
[Top&uarr;](#top)   
***   
## [Processing FMA](#processing-fma)   
HOD of a department raises the request to process FMA. EAR is created for the request and approved automatically. Then ERR is created automatically. Vertical head gets intimation about the ERR. Rest of the flow is same as [ERR Process](#err-process).   
[Top&uarr;](#top)   
***   
## [Budgeting](#budgeting)   
### [Types of Budgets](#types-of-budgets)   
Budgets are of two types:   
1. Capital Budget: Budget for a particular purpose.   
2. Revenue Budget: Budget for general expense.   
### [Process](#process)   
1. Login with roles Finance Head + Accounts Admin.   
2. Under Expense Management go to Dashboard -> Month Wise Year Budget.   
3. In case any additions/modifications are made in any cost center then the RefreshCostCenterList_xxxx (xxxx is the financial year) button on the navigation bar is to be clicked once.   
In case any addition/modification is made in any monthly budget then the RefreshMonthlyBudgetUploadStats button is to be clicked once.   
In case any addition/modification is made in any budget manually then the RefreshManualBudgetUploadStats button is to be clicked once.   
In case any addition/modification is made in any expense then the RefreshExpenseStats button is to be clicked once.   
[Top&uarr;](#top)   
***   
## [Data Model](#data-model)   
### (HOD Login)   
**Expense Approval -> Raise New Request**   
* Name: Name of the Expense   
* Description: Description of the Expense   
* Total Approval Amount: Total amount to be approved   
* Advance Amount: Advance amount required   
* Vendor: Select Vendor name from the drop down   
* Issue To (New Vendor): New vendor name in case the name is not present in the drop down   
* Issue Mode: Mode of amount to be issued (Cash, Cheque, Transfer, RTGS).   
* Issue Comments: Comments about the issuing of Laxmi   
* Priority: To be selected from P1(URGENT), P2(HIGH), P3(MEDIUM), P4(LOW)   
* Category: REVENUE by default   
* Status: SUBMIT by default   
* Submit: Submit button   
   
**Expense Reimbursement -> File Report**   
* No. of Items in SettlementForm: The nearest value which is more than or equal to the number of receipts to be entered.
* Settle: Button to settle the EAR.   
**Expense Reimbursement Form**   
* Bill Payment Mode: Mode of payment (Cash, Cheque, Transfer, RTGS)   
* Particulars: Text field   
* Bill Availability: Bill Available / Not Available   
* Amount: Bill Amount   
* Vendor: Vendor from whom purchase was made   
* Bill No.: Bill Number   
* Bill Date: Billing date   
   
### (VH Login)   
**Expense Approval -> Submitted Requests**   
* Status: Can be one of APPROVE / REJECT / ESCALATE   
* Submit: Submit button    
   
**Expense Reimbursement -> Submitted Reports**   
* Review Comments: Can be any text   
* Status: Can be one of APPROVE / REJECT / ESCALATE   
* Submit: Submit button   