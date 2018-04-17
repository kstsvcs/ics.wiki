#### [Top](#top)ics covered   
Purpose     
About the Facility Management Module Structure   
Facility Group   
Facility   
FacilityRate   
Facility Booking   
***
## Purpose 
To enable facility management related procedures.   
***
## About the Facility Management Module Structure
Facilities are grouped under facility groups. For ex., all mridangas can be grouped under a facility group called Mridanga, all halls can be grouped under a facility group called Hall.   
Each facility group can have one or many unique facilities under it. For ex., the facility group Mridanga can have Mridanga01, Mridanga02 etc.; the facility group Hall can have Hall-101, Hall-102 etc. **A facility has to be under a facility group.**      
Rate, if applicable can be added for a facility.   
Booking of the facility can be done.   
***
## Facility Group 
Facility Group can be created by clicking the + button at the bottom of the Facility Group List grid, entering the details on the dialog opened and clicking the Submit button. **The code for the facility group should be unique for each facility group.**    
A Facility Group can be modified by selecting the facility group and clicking the update (pencil) button at the bottom of the Facility Group List grid, making the modifications and clicking the save button at the bottom of the grid.   
Similarly, a Facility Group can be deleted by selecting the facility group and clicking the delete (trash can) button at the bottom of the Facility Group List grid.   
***
## Facility
Each facility falls under some facility group.   
A facility can be added by selecting a facility group and then clicking the + button at the bottom of the Facility List grid, entering the details on the opened dialog and clicking the Submit button. **The code for each facility and facility group must be unique.**   
A Facility can be modified by selecting the facility and clicking the update (pencil) button at the bottom of the Facility List grid, making the modifications and clicking the save button at the bottom of the grid.   
Similarly, a Facility can be deleted by selecting the facility and clicking the delete (trash can) button at the bottom of the Facility List grid.   
All facilities listed in the Facility List grid can be exported to a csv file by clicking the Export button at the bottom of the Facility List grid.    
***
## Facility Rate
Rate may or may not be applicable for a facility. In case rate is applicable, it can be added by selecting the facility group first, then selecting a facility and clicking on the + button at the bottom of the FacilityRate List grid. In case if the same facility has different rates on different days, for ex., a hall may have some rate on weekdays and another rate on weekends. In that case, 2 records with different rates can be added for FacilityRate. The category field for the first record can be 'WeekDays' and that for the other can be 'WeekEnds'. ValidFrom and ValidTo fields contain the Validity dates for the rates. If the rate is still applicable then the ValidTo field can be kept blank.     
***
## Facility Booking
A facility booking can be added by selecting the facility group first, then selecting a facility and clicking on the + button at the bottom of the Facility Booking List grid. The facility can then be booked by selecting the row in the Facility Booking List grid and clicking the Book button at the bottom of the grid.   
In case if some more facilities are to be added to the existing booking, they can be added by selecting the facility group first, then selecting a facility and clicking on the Add button and entering the Facility Group and Facility Code on the dialog opened and clicking the Submit button.   
      

