#### [Top](#top)ics covered   
I. Purpose     
II. About the Facility Management Module Structure   
III. Facility Group   
--Creating a Facility Group   
--Modifying a Facility Group   
--Deleting a Facility Group   
IV. Facility   
--Adding a Facility   
--Modifying a Facility   
--Deleting a Facility    
--Exporting Facilities   
V. Facility Booking   
--Adding a Facility Booking   
--Modifying a Facility Booking   
--Deleting a Facility Booking   
--Returning a Facility   
VI. FacilityRate   
--Adding Rate to Facility   
--Modifying Facility Rate   
--Deleting Facility Rate   
VII. Payment(s)   
--Adding a Payment   
--Modifying a Payment   
--Deleting a Payment   
--Printing a Payment Receipt   
VIII. Facility Sets   
--Creating a Facility Set   
--Issuing from Set   
***
## I. Purpose 
To enable facility management related procedures.   
***
## II. About the Facility Management Module Structure
Facilities are grouped under facility groups. For ex., all mridangas can be grouped under a facility group called Mridanga, all halls can be grouped under a facility group called Hall.   
Each facility group can have one or many unique facilities under it. For ex., the facility group Mridanga can have Mridanga01, Mridanga02 etc.; the facility group Hall can have Hall-101, Hall-102 etc. **Each facility has to be under a facility group.**      
Booking of the facility can then be done.   
Facility Sets are a set of facilities which are likely to be booked together. For ex., there is a likelihood that karatal, mridanga, sound system and mat are booked together for kirtan / lecture. These facilities can come under a facility set.   
***
## III. Facility Group 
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
## IV. Facility
Each facility falls under some facility group.   
### Adding a Facility   
1. Login as Facility Admin.   
2. Select a facility group in the Facility Group List grid under which the facility is to be added.   
3. Enter the details on the dialog opened and click the Submit button.  **Each facility and facility group must have a unique code.**   
### Modifying a Facility   
1. Login as Facility Admin.   
2. Select a facility in the Facility List grid.   
3. Click the update (pencil) button at the bottom of the grid.   
4. Make the modifications and click the save button at the bottom of the grid.   
### Deleting a Facility    
1. Login as Facility Admin.   
2. Select the facility in the Facility List grid.   
3. Click the delete (trash can) button at the bottom of the grid.   
***
### Exporting Facilities   
Click the Export button at the bottom of the Facility List grid to export the facilities to a csv file.   
***
## V. Facility Booking
### Adding a Facility Booking   
1. Login as Facility Admin.   
2. Click on the + button at the bottom of the Facility Booking List grid.   
3. Enter the details on the dialog opened and click the Submit button.   
***
### Modifying a Facility Booking   
1. Login as Facility Admin.   
2. Select a facility group in the Facility Group List grid.   
3. Select facility in the Facility List grid.   
4. Select the facility booking in the Facility Booking List grid.   
5. Click the update (pencil) button at the bottom of the grid.   
6. Make the modifications in the dialog opened and click the Submit button.   
***
### Deleting a Facility Booking   
1. Login as Facility Admin.   
2. Select a facility group in the Facility Group List grid.   
3. Select facility in the Facility List grid.   
4. Select the facility booking in the Facility Booking List grid.   
5. Click the delete (trash can) button at the bottom of the grid.   
***   
### Returning a Facility   
1. Login as Facility Admin.   
2. Select the Facility Booking in the Facility Booking List grid.   
3. Click the Return button at the bottom of the grid.   
***   
## VI. Facility Rate
Rate may or may not be applicable for a facility.   
In case if the same facility has different rates on different days, for ex., a hall may have some rate on weekdays and another rate on weekends. In that case, 2 records with different rates can be added for FacilityRate. The category field for the first record can be 'WeekDays' and that for the other can be 'WeekEnds'. ValidFrom and ValidTo fields contain the Validity dates for the rates. If the rate is still applicable then the ValidTo field can be kept blank.     
### Adding Rate to Facility   
1. Login as Facility Admin.   
2. Select a facility group in the Facility Group List grid.   
3. Select facility in the Facility List grid.   
4. Click the + button at the bottom of the FacilityRate List grid.   
5. Enter the details on the dialog opened and click the Submit button.   
***      
### Modifying Facility Rate   
1. Login as Facility Admin.   
2. Select a facility group in the Facility Group List grid.   
3. Select facility in the Facility List grid.   
4. Select the rate in the FacilityRate List grid.   
5. Click the edit (pencil) button at the bottom of the grid.   
6. Modify the details on the dialog opened and click Submit.   
***      
### Deleting Facility Rate   
1. Login as Facility Admin.   
2. Select a facility group in the Facility Group List grid.   
3. Select facility in the Facility List grid.   
4. Select the rate in the FacilityRate List grid.   
5. Click the delete (trash can) button at the bottom of the grid.   
***      
## VII. Payment(s)
Payments can be added to the Facility Booking.   
### Adding a Payment   
1. Login as Facility Admin.   
2. Select a facility group in the Facility Group List grid.   
3. Select facility in the Facility List grid.   
4. Select the Facility Booking in the Facility Booking List grid.   
5. Click the + button at the bottom of the Payment(s) grid.   
6. Enter the details on the dialog opened and click Submit.   
***
### Modifying a Payment   
1. Login as Facility Admin.   
2. Select a facility group in the Facility Group List grid.   
3. Select facility in the Facility List grid.   
4. Select the Facility Booking in the Facility Booking List grid.   
5. Select the Payment in the Payment(s) grid.   
6. Click the edit (pencil) button at the bottom of the Payment(s) grid.   
7. Enter the details on the dialog opened and click Submit.   
***
### Deleting a Payment   
1. Login as Facility Admin.   
2. Select a facility group in the Facility Group List grid.   
3. Select facility in the Facility List grid.   
4. Select the Facility Booking in the Facility Booking List grid.   
5. Select the Payment in the Payment(s) grid.   
6. Click the delete (trash can) button at the bottom of the Payment(s) grid.   
***
### Printing a Payment Receipt   
1. Login as Facility Admin.   
2. Select a facility group in the Facility Group List grid.   
3. Select facility in the Facility List grid.   
4. Select the Facility Booking in the Facility Booking List grid.   
5. Select the Payment in the Payment(s) grid.   
6. Click the Print button at the bottom of the Payment(s) grid.   
7. Click the Print button on the 'Print Payment Receipt' dialog.   
***
## VIII. Facility Sets
### Creating a Facility Set
1. Login as Facility Admin.   
2. Click the FacilitySet button in the navigation bar.   
3. On the 'Facility Sets List' tab opened, click the 'SET ITEMS' button.   
4. On the 'Add to Facility Set' dialog opened, enter the details and click the Save button.   
***
### Issuing from Set
1. 1. Login as Facility Admin.   
2. Click the IssueFromSet button in the navigation bar or on the 'Facility Sets List' tab.   
3. On the 'Issue Facility Set List' tab opened, enter the data in the fields and click Submit.   
***