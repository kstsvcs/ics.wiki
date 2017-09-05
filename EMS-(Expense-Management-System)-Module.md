# EMS - Expense Management System
## Purpose:
To manage expenses across various departments of the temple.
### Process:
HOD running the department raises **EAR (Expense Approval Request)**. Vertical Head approves / rejects the EAR. If the EAR is approved, the vendor is approached by the HOD. **ERR (Expense Reimbursement Request)** is made after the payment / advance payment.Every department has a costcenter(may be a profit center or not) to maintain budget/expense related transaction. Every costcenter belong to a costcategory of a center.The head of the costcenter is called HOD. a group of costcenters under a costcategory is called costcentergroup. The head of costcentergroup is called VH(Vertical Head).This is the economical tree structure of a center.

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
> **cc -> cost centre


## Roles : 

**HOD,VH,CostCategoryOwner,Finance Head,Accountant,HR ** -

 ### HOD(ROLE_CC_OWNER) :+1:  HOD running the department raises **EAR (Expense Approval Request)**.

 ### VH(ROLE_CG_OWNER) :+1:  Vertical Head approves / rejects the EAR.

 ### CostCategoryOwner(ROLE_COSTCAT_OWNER) :+1:  Configure all costcenters under a cost category.

 ### Finance Head(ROLE_FINANCE) :+1:  configure everything for all costcategory.

 ### HR(ROLE_HR_MGR) :+1:  Handling human resource issues,assign FMA, managing employees like. leave record,payment issues etc.

## Data Model : 

  ### Data Model for HOD - 
   *  
   * 
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *

### Data Model for VH - 
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *

### Data Model for CostCategoryOwner -
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *

### Data Model for Finance Head -
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *

 ### Data Model for HR -
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *
   *

### Invoice domain mapping :+1:  

attribute **code **is used to store **HSN **and **taxrate **is used for **GST**.

### Invoice domain mapping :+1:

  **bloodGroup **is used for **GSTIN**

## Use Cases :  

  ### For Cost Category Owner :- 
        Can only view all Expense Management related data. Such as all vertical and departments(Cost Centers) assign to the vertical. Expense details are also available but no edit/modification is allowed to this role.
**Note : ** Introduced new role CostCategoryOwner for creating DirectIDT across all costCenters under that costCategory.Here in the form, fromCostCenter will show all costcenter of the costCategory in which yhe person loggedin.

  ### For Finance Head :- 
        Managing department(costcenter) and vertical(costcentregruop). Configuring budget and budget plan and handling some lock to grant access permission for other users.
  
 ### For Accountant :- 
        Issuing FMA advance,advance,creation of voucher, configure ledger head,bounce check,handling directIDT and incomplete settlement,

  ### For HOD :- HOD running the department raises **EAR (Expense Approval Request) **.Submit file report(ERR),processing salary of the employee.
     On logging it gives 4 menus 

     1. Invoices -> sow all invoice created at the time of ERR submission.Invoice is created automatically for each ERR line item with invoice available after submission of ERR.Then HoD can manually add line items for each invoice. To add line item for an invoice go to expense management tab -> click invoices -> select an invoice for top table(invoice list) -> click add items -> fill item(multiple item u can add) details ->submit.
                    
     2. Expense Approval -

          * Raise New Request - To raise a request go to expense management tab -> click Raise new request -> fill the form -> submit.
   Details of the form :+1: 
  
          * Draft Request - A filled in EAR form at saved state, not submitted,which can be submitted in future.
          * Submitted Request - Show all submitted EAR
          * Approved Request - Show all approved EAR
          * Rejected Request - If EAR is rejected by VH, it will show here
          * Escalated Request - Request for increasing EAR amount

     3. Expense Reimbursement - 

          * File Report - It keeps records of all expense details for the approved EAR. Actually this is used to settle.To file report for an approved EAR go to click on file report -> It will show all unsettled Expense with no of expense items-> choose no of items -> select a row you want to settle -> fill your expenses each line for each item in your bill -> Submit

Note: amount can not be more than EAR approved amount.
          * Draft Reports - 
          * Submitted Reports - Show all submitted File report
          * Approved Reports - Show all File report approved by VH
          * Rejected Reports - Show all rejected file report
          * Escalated Reports - 
          * Settled Reports - Show all settled report
       

     4. Dashboard - 
   
        * Expense Summary - show details of Budget Summary,Budget Upload Details,Manual Updates List,Budget updates by EMS Process,Donationsummary List,Donations List.
        * Budget Summary - 
        * Statement - 
        * Month Wise Year Budget - 
     
     5. Help -  

 **HR Management** - On click this tab it shows 4 tables......

### For VH :-

   On logging it opens two tabs(Expense Management,HR Management)
   **Expense Management** - On click this tab it shows 4 menus......

     1. Expense Approval -
          
          * Submitted Request - To approve submitted EAR request
          * Approved Request - Show all approved EAR request by the VH
          * Rejected Request - Show all rejected EAR request by the VH
          * Escalated Request - 

     2. Expense Reimbursement - 

          * Submitted Reports - To approve submitted ERR request
          * Approved Reports - Show all approved ERR request by the VH
          * Rejected Reports - Show all rejected ERR request by the VH
          * Escalated Reports - 
          * Settled Reports - Show all settled invoice by the VH
       

     3. Dashboard - 
   
        * Expense Summary - Show expense summary for all cost centers under the VH
        * Budget Summary - Show budget summary for all cost centers under the VH
        * Statement - 
        * Month Wise Year Budget - 
     
     4. Help - 

 **HR Management** - On click this tab it shows 4 tables......
 
### For HR :- Load individual details to the system and assign of FMA for individual(Basic,allowance,tax etc), 

## Important FAQs : 

 Q. What is budget category ?
Ans :-1:  

 Q. What is cost Category?
 Ans :+1:  A number of cost centers are under a cost category to make laxmi related work easy.One center  can have more than one cost category.

Q. What is Cost Center ?
Ans :+1:  A cost center is assigned to a department if there is any laxmi transaction. This defines budget for a department.The head of cost center is HOD

Q. What is Cost Center Group ?
Ans :+1: A number of cost center in a particular cost category makes cost center group. This makes it easy to handle cost centers because there may be many cost centers under a cost category and it is difficult to maintain all by one. The head of cost Center Group is Vertical Head(VH)
 
Q. What is EAR?
Ans :+1: EAR stands for Expense Approval Request. For any expense in a department first HOD should rise a  approval request to the VH. To create EAR goto Expense Management section.

Q. What is ERR?
Ans :+1: Giving all expense details for a approved EAR , ERR is submitted by HOD and approved by VH and settled by

Q. Why I can not raise EAR even after filling all details ?
Ans :+1: Check your budget is less than the EAR amount or not? If so update budget.

Q. How to update budget and who has the permission ?
Ans :+1: Finance head can update budget for all cost centers in a center.

Q. How to create ERR request by HOD?
Ans :+1:  Goto Expense Reimbursement -> click File report -> choose no of expense items -> select an Invoice-> click settle -> Fill expense details -> click Submit

Q. How to approve EAR by Vertical Head(VH) ?
Ans :+1:  Goto Expense Approval -> click Submitted request -> click one EAR request -> check details and put a comment -> click Submit

Q. Q. How to approve ERR by Vertical Head(VH) ?
Ans :+1:  Goto Expense Reimbursement -> click Submitted request -> click one ERR request -> check details and put a comment -> click Submit

Q. When EAR is auto approved at the time of EAR creation ?
Ans :+1: 

Q. What is the process to issue loan to the individual?
Ans :+1: First HOD will create a loanEAR and submit it to VH for approval for the individual. Then if VH approve that loan/advance , Accountant(ROLE_ACC_USER) will create a voucher for that loan and issue the load by making this voucher ready.
**step 1:**
create loanEAR by HOD :-1: 
  Goto Expense Management tab -> click HR -> click HR Management ->Now select the individual from top table(volunteers) and click **LoanEAR ** button(present below that table) -> fill amount and other details -> submit

** step 2: ** 
Approve by VH :-1: 
 Go to Expense Management tab -> click Expense Approval -> click Submitted Request -> click requested loanEAR from the list that you want to approve -> put comments -> select Approve and click **Submit **button.

** Step 3: ** 
 Issue loan by creating voucher and make it ready by Accountant :-1: 
Goto Expense management -> Click Open FMA Advance -> select row for that loan from top table and click **advance **button(present just below the table) -> fill details(comments,Paymentmode etc) -> Submit. 
This will create a voucher. Now to make it ready click on Voucher tab -> select the row for the voucher from the top table(Voucher List) -> click ready button(present just below the table) -> fill payment details -> Submit
