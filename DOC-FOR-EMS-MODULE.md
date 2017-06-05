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
## Data Model : 
## Use Cases : 
## Important FAQs : 