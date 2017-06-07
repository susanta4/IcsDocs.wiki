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


## Use Cases :  

  ### For Cost Category Owner :- 
        Can only view all Expense Management related data. Such as all vertical and departments(Cost Centers) assign to the vertical. Expense details are also available but no edit/modification is allowed to this role.

  ### For Finance Head :- 
        Managing department(costcenter) and vertical(costcentregruop). Configuring budget and budget plan and handling some lock to grant access permission for other users.
  
  ### For HOD :- On logging it gives 4 menus 

     1. Expense Approval -

          * Raise New Request - To raise a request go to expense management tab -> click Raise new request -> fill the form -> submit.
   Details of the form :+1: 
  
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

 **HR Management** - On click this tab it shows 4 tables......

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

 **HR Management** - On click this tab it shows 4 tables......
 

### For CostCategoryOwner :-

### For Finance Head :-

### For HR :-

## Important FAQs : 

 Q. What is budget category ?
Ans :-1:  

 Q.