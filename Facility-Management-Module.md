#### [Top](#top)ics covered   
Purpose     
About the Facility Management Module Structure   
Facility Group   
Facility   
Facility Booking   
FacilityRate  (Future Enhancement)
***
## Purpose 
To enable facility management related procedures.   
***
## About the Facility Management Module Structure
Facilities are grouped under facility groups. For ex., all mridangas can be grouped under a facility group called Mridanga, all halls can be grouped under a facility group called Hall.   
Each facility group can have one or many unique facilities under it. For ex., the facility group Mridanga can have Mridanga01, Mridanga02 etc.; the facility group Hall can have Hall-101, Hall-102 etc. **Each facility has to be under a facility group.**      
Booking of the facility can then be done.   
Facility Sets are a set of facilities which are likely to be booked together. For ex., there is a likelihood that karatal, mridanga, sound system and mat are booked together for kirtan / lecture. These facilities can come under a facility set.   
***
## Facility Group 
### Creating a Facility Group   
1. Login as Facility Admin.   
2. Click on the + button at the bottom of the Facility Group List grid.   
3. Enter the details on the dialog opened and click the Submit button. **Each facility group must have a unique code.**      
### Modifying a Facility Group   
1. Login as Facility Admin.   
2. Select the facility group in the Facility Group List grid.   
3. Click the update (pencil) button at the bottom of the grid.   
4. Make the modifications and click the save button at the bottom of the grid.   
### Deleting a Facility Group   
1. Login as Facility Admin.   
2. Select the facility group in the Facility Group List grid.   
3. Click the delete (trash can) button at the bottom of the grid.   
***
## Facility
Each facility falls under some facility group.   
### Adding a Facility   
1. Login as Facility Admin.   
2. Select a facility group in the  Facility Group List grid under which the facility is to be added.   
3. Enter the details on the dialog opened and click the Submit button.  **Each facility and facility group must have a unique code.**   
A facility can be added by selecting a facility group and then clicking the + button at the bottom of the Facility List grid, entering the details on the opened dialog and clicking the Submit button. **Each facility and facility group must have a unique code.**   
A Facility can be modified by selecting the facility and clicking the update (pencil) button at the bottom of the Facility List grid, making the modifications and clicking the save button at the bottom of the grid.   
Similarly, a Facility can be deleted by selecting the facility and clicking the delete (trash can) button at the bottom of the Facility List grid.   
All facilities listed in the Facility List grid can be exported to a csv file by clicking the Export button at the bottom of the Facility List grid.    
***
## Facility Booking
A facility booking can be done by selecting the facility group first, then selecting a facility and clicking on the + button at the bottom of the Facility Booking List grid.   
In case if some more facilities are to be added to the existing booking, they can be added by selecting the facility group first, then selecting a facility and clicking on the Add button and entering the Facility Group and Facility Code on the dialog opened and clicking the Submit button.   
***
## Returning a Facility

***   
## Facility Rate (Future Enhancement)
Rate may or may not be applicable for a facility. In case rate is applicable, it can be added by selecting the facility group first, then selecting a facility and clicking on the + button at the bottom of the FacilityRate List grid.   
In case if the same facility has different rates on different days, for ex., a hall may have some rate on weekdays and another rate on weekends. In that case, 2 records with different rates can be added for FacilityRate. The category field for the first record can be 'WeekDays' and that for the other can be 'WeekEnds'. ValidFrom and ValidTo fields contain the Validity dates for the rates. If the rate is still applicable then the ValidTo field can be kept blank.     
***      

