## Purpose : 
Issuing books to the distributors, ordering required books to vendors, managing book master and challan management.
***
## Process : 
Jivadaya Admin running the department create a new order. Then issue this order with/without any book by creating a challan in DRAFT state.Later adding required books to that challan and make it prepare and issue those books to the distributor. At last settle that challan with receiving due payment.
***
## Roles : 
Roles involved in this module -- 1. JDADMIN(ROLE_JIVADAYA_ADMIN) 2. Jivadaya Clerk(ROLE_JIVADAYA_CLERK) 3. Jivadaya User(ROLE_JIVADAYA_USER)   
***
## Jivadaya Configuration
1. Setup the application (https://github.com/kstsvcs/ics/wiki/Application-Setup).    
2. Go to IcsUser and create an individual.   
3. Go to role/gridlist page and assign the role JDADMIN to the created individual.   
4. Go to IcsUser and create an individual with legal name 'Jivadaya Collection'.   
5. Go to Language and create some languages with category='Jivadaya' and type='Book'.   
6. Login with the loginid of the individual to whom JDADMIN role is assigned.   
***
## New Supplier
When the NewSupplier button below Inward Invoice List in Inward Entry is clicked, the details are taken and new supplier is created with the role 'JivadayaSupplier'. Category of the role is 'System'.
***
## CRUD on Book Stock
CRUD can be done on Books and book stock through the Book Master tab.
***
## Placing order by book distributor
