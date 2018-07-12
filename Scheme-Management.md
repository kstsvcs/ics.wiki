#### [Top](#top)ics covered
[Purpose](#purpose)   
[Roles](#roles)   
[Creating Scheme](#creating-scheme)   
[Creating Gift for Scheme](#creating-gift-for-scheme)   
[Issuing Gift to Donor](#issuing-gift-to-donor)   
[Redeeming a Gift](#rRedeeming-a-gift)   
***
## [Purpose](#purpose) 
To manage the donation schemes and gifts.   
[Top&uarr;](#top)   
***
## [Roles](#roles)
* DonationAdmin: CRUD operations on scheme, donation, gift, issuing gift, .   
[Top&uarr;](#top)   
***
## [Creating Scheme](#creating-scheme)   
By default a default cost category and cost center exists.   
In case if relevant cost category and cost center don't exist then they have to be created through the Accounts module.   
1. Login with a user with role DonationAdmin.   
2. Click on the Donation tab and click on 'Scheme List' button on the navigation bar.   
3. Click on + button at the bottom of the Scheme List grid.   
4. Enter the details on the 'Add Record' dialog and click on Submit button.    
The newly created scheme will be displayed in the Scheme List grid and also in the scheme dropdown on Donation entry page when the cost center of the scheme is selected.   
_Cost Center should be selected if the scheme has to be visible on the DonationRecord create page with DonationExecutive login. In case if Cost Center and Cost Category do not exist, default Cost Category and Cost Center are created when the first scheme is created and they are assigned to the scheme._   
    [Top&uarr;](#topics-covered)   
***
## [Creating Gift for Scheme](#creating-gift-for-scheme)   
1. Login with a user with role DonationAdmin.   
2. Click on the Donation tab and click on 'Scheme List' button on the navigation bar.   
3. Select the scheme in the Scheme List grid.
4. Click on + button at the bottom of the Gift List for Scheme grid.   
5. Enter the details on the dialog opened and click the Submit button.   
The newly created gift will be displayed in the Gift List for Scheme grid.   
    [Top&uarr;](#topics-covered)   
***
## [Issuing Gift to Donor](#issuing-gift-to-donor)   
1. Login with a user with role DonationAdmin.   
2. Click on the Donation tab and click on 'Scheme List' button on the navigation bar.   
3. Select the scheme in the Scheme List grid.   
4. Select the gift in the 'Gift List for Scheme' grid.   
5. Click on Issue button at the bottom of the 'Gift List for Scheme' grid.   
6. Enter details on the 'Issue Gift' dialog opened and click the Submit button.
The newly issued gift will be displayed in the 'Gifts Issued for Scheme' grid and the donor name will be displayed in the 'Donated Individual List for Scheme' grid.   
    [Top&uarr;](#topics-covered)   
***
## [Redeeming a Gift](#rRedeeming-a-gift)   
1. Login with a user with role DonationAdmin.   
2. Click on the Donation tab and click on 'Scheme List' button on the navigation bar.   
3. Select the scheme in the Scheme List grid.   
4. Select the gift in the 'Gift List for Scheme' grid.   
5. Select the record in the 'Gifts Issued for Scheme' grid.   
6. Click on the Redeem button at the bottom of the grid.   
The status of the gift will be changed from 'APPLIED' to 'USED'.   
    [Top&uarr;](#topics-covered)   
***
