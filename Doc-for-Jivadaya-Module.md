# JIVADAYA

## Purpose : 
Issuing books to the distributors, ordering required books to vendors, managing book master and challan management.

## Process : 
Jivadaya Admin running the department create a new order. Then issue this order with/without any book by creating a challan in DRAFT state.Later adding required books to that challan and make it prepare and issue those books to the distributor. At last settle that challan with receiving due payment.

## Roles : 
Roles involved in this module -- 1. JDADMIN(ROLE_JIVADAYA_ADMIN) 2. Jivadaya Clerk(ROLE_JIVADAYA_CLERK) 3. Jivadaya User(ROLE_JIVADAYA_USER)

## Data Model : 

## Use Cases : 
  ### For role Jivadaya Admin : 
    On logging it gives 10 menus - 1. Individual 2.Book Master 3. Order Management 4.Inward Entry 5.Challan Management 6. Campaign Management 7.Scores 8. Reports 9. DashBoard 10. Search 
       
    1. Individual :+1: it shows all individuals of the logged in department. You can add new individual using 'create' button.

   2. Book Master :+1: It shows all books and their stocks,price etc. If there is multiple books entry for a particular book then you can merge all books to the original one by using 'Merge' button present bottom of the Book list table. You can also add,update,delete books using other buttons(+,/ etc) present there. To handle(add,update,delete) bottom table(BookStock List) first select a book from top table(Book List). Bulk upload of books is also possible , to know procedure check FAQs.

  3. Order Management :+1:  On clicking this tab it will show all order with book details for each order. First table(BookOrder List) shows all orders where as 2nd table(Book Order Line Item(s) List) shows books for a particular order. You can make a new order using button **'New'** _(click new -> enter distributor name,it will auto complete the form if distributor details present in the system, else fill all details except icsid)_, put a comments -> click Submit.

Note : you can place new order with an existing unsettled challan, then you have to put refNo in the Unsettled Challan(refNo) box from the given unsettled challan list provided bottom of the dialog.The first section of a challan seperated by '/' is the ref No.
 



## Important FAQs : 