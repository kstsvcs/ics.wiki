### Topics covered   
[Purpose](#purpose)      
[Roles](#roles)     
[Create Individuals](#create-individuals)    
[Update Individuals](#update-individuals)   
[Merge Individuals](#merge-individuals)   
***
## [Purpose](#purpose)   
ICS is a web based system to manage the various workflows involving the Temple, Congregation and Public/WellWisher ; all centered around the individual.   
***  
## [Roles](#roles)   
The individual module is accessible by the roles:   
ROLE_ADMIN, ROLE_BACKOFFICE, ROLE_COUNSELLEE, ROLE_COUNSELLOR, ROLE_COUNSELLOR_ADMIN, ROLE_DATA_CLEAN, ROLE_DONATION_COORDINATOR, ROLE_DONATION_ECS, ROLE_DONATION_EXECUTIVE, ROLE_DUMMY, ROLE_FINANCE, ROLE_HR_MGR, ROLE_ICS_APP, ROLE_JIVADAYA_ADMIN, ROLE_JIVADAYA_CLERK, ROLE_KITCHEN_ADMIN, ROLE_NVCC_ADMIN, ROLE_PATRONCARE, ROLE_PATRONCARE_USER, ROLE_TMC, ROLE_VOICE_ADMIN, ROLE_VOICE_SEC, ROLE_ADMIN_USER, ROLE_POS_ADMIN, ROLE_LIB_ADMIN   
***
## [Create Individuals](#create-individuals)   
### By uploading csv file   
* Csv file with data for bulk creation of Individuals can be uploaded by logging in as a user with the role ROLE_ADMIN and clicking on the ADVANCED tab. The UI for uploading the csv file is on the right of the screen.   
* User with role ROLE_DATA_CLEAN can upload csv file for bulk creation of individuals through the individual/list page.   
### Through UI   
Click on Individual tab -> Create button on the menu bar. Enter the details and click on the create button.   
## [Update Individuals](#update-individuals)   
### Through UI   
Click on Individual tab -> Click on the legal name of the individual in the individual list grid. Click on the Edit buttonin the menu bar on the 'Show Individual' page. Modify the individual details and click on Update button.   
### Update Counsellees by uploading csv file   
Csv file with the individual data for updation can be uploaded by users with the role ROLE_COUNSELLOR by clicking on the 'COUNSELLEE MANAGEMENT' tab.   
## [Merge Individuals](#merge-individuals)   
Functionality available to users with the role ROLE_DATA_CLEAN.   
* Login as user with the role ROLE_DATA_CLEAN.   
* click on the Individual tab to go to the individual/list page.   
* Click on the Merge button on the menu bar.   
* Enter duplicate individual icsid and master individual icsid.   
* Click on merge button.   
Duplicate individual will be merged with the master individual and the duplicate individual will be deleted.   
