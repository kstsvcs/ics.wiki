#### [Top](#top)ics covered
[Purpose](#purpose)   
[Roles and Rights](#roles-and-rights)   
[Data Model](#data-model)   
***
## [Purpose](#purpose) 
Purchase and sales of items across departments   
    <div align="right"> [Top&uarr;](#topics-covered) </div>   
***
## [Roles and Rights](#roles-and-rights)   
Roles involved are:   
* ItemAdmin: Can add or delete items across departments. Admin assigns which department's items can be added/deleted by ItemAdmin.   
* POSAdmin: Can purchase and sell items across departments. POSAdmin can manage(add,update,delete) items if the running department is not managed by ItemAdmin, but rate and stock can be updated in any condition. Download some report and configure some setting(eg. whether overhead percentage is applicable or not) for items is also allowed to POSAdmin.
* Admin: Can map POSadmin departments to a specific ItemAdmin. Login with ROLE_ADMIN -> goto URL  http://localhost:8080/ics/helper/configItemDeptMapping ->It will open a grid for mapping departments.   
    [Top&uarr;](#topics-covered)   
***