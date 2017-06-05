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

**HOD,VH,CostCategoryOwner,Finance Head,HR ** -

 ### HOD(ROLE_CC_OWNER) -- HOD running the department raises **EAR (Expense Approval Request)**.

 ### VH(ROLE_CG_OWNER) -- Vertical Head approves / rejects the EAR.

 ### CostCategoryOwner(ROLE_COSTCAT_OWNER) -- Configure all costcenters under a cost category.

 ### Finance Head(ROLE_FINANCE) -- configure everything for all costcategory.

 ### HR(ROLE_HR_MGR) -- 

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


## Use Cases : 
  
  ### For HOD :- On logging it gives 4 menus 

     1. Expense Approval -

          * Raise New Request - Here HOD rise a request for expense.On clicking it opens a form if there is no unsettle approved request.Fill the form :-1:  
      
          * Draft Request -
          * Submitted Request - 
          * Approved Request - 
          * Rejected Request - 
          * Escalated Request - 

     2. Expense Reimbursement - 

          * File Report - 
          * Draft Reports -
          * Submitted Reports - 
          * Approved Reports - 
          * Rejected Reports - 
          * Escalated Reports - 
          * Settled Reports - 
       

     3. Dashboard - 
   
        * Expense Summary -
        * Budget Summary - 
        * Statement - 
        * Month Wise Year Budget - 
     
     4. Help -  

### For VH :-

   On logging it opens two tabs(Expense Management,HR Management)
   **Expense Management** - On click this tab it shows 4 menus......

     1. Expense Approval -
          
          * Submitted Request - 
          * Approved Request - 
          * Rejected Request - 
          * Escalated Request - 

     2. Expense Reimbursement - 

          * Submitted Reports - 
          * Approved Reports - 
          * Rejected Reports - 
          * Escalated Reports - 
          * Settled Reports - 
       

     3. Dashboard - 
   
        * Expense Summary -
        * Budget Summary - 
        * Statement - 
        * Month Wise Year Budget - 
     
     4. Help - 
 

### For CostCategoryOwner :-

### For Finance Head :-

### For HR :-

## Important FAQs : 

 Q. What is cost Category?
 Ans :+1: 

Q. What is Cost Center ?
Ans :+1:  

Q. What is cost Center Group ?
Ans :+1: 

Q. What is EAR?
Ans :+1: 

Q. What is ERR?
Ans :+1: 

Q. Why I can not raise EAR even after filling all details ?
Ans :+1: 

Q. How to update budget and who has the permission ?
Ans :+1: 

Q. 
