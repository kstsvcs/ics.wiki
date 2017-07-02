#### [Top](#top)ics covered
[Purpose](#purpose)   
[Roles Related to Marriage Board](#roles-related-to-marriage-board)  
[Creating users with Roles](#creating-users-with-roles)   
[Workflow](#workflow)   
[Inactivity Consequences](#inactivity-consequences)   
[Reports](#reports)   
[Personal Dashboard](#personal-dashboard)   
[Customise Candidate Default Sample Picture](#customise-candidate-default-sample-picture)
***
## [Purpose](#purpose) 
We at Marriage Board are Committed to Finding you the suitable Krishna Counscious Life partner to assist you in your Service to Their Lordships..   
[Top&uarr;](#top)   
***
## [Roles Related to Marriage Board](#roles-related-to-marriage-board)
* ROLE_MB_CANDIDATE: The candidate who avails of the marriage board facility.
* ROLE_MB_MEMBER: Marriage board authority who can access the records assigned to him.
* ROLE_MB_SECRETARY: Marriage board authority who can access the records of the centre he belongs to.
* ROLE_MB_ADMIN: Marriage board authority who can access records of all centres.   
[Top&uarr;](#top)   
***
## [Creating users with Roles](#creating-users-with-roles)
* The centre_role domain is used for particular centre. Centre type should be 'MainCentre' in the database. For ex.,   
-- mark the Pune centre as MainCentre   
update centre set type='MainCentre' where name='Pune';
* Write a query so that the roles with cateogry 'System' are seen in the role/gridlist for the logged in centre.   
insert into centre_role (centre_id,role_id,version,date_created,last_updated) select (select id from centre where type='MainCentre'),id,0,'2016-01-01 00:00:00','2016-01-01 00:00:00' from role where category='System';
* Login with a individual with ICS role as ROLE_ADMIN. Create an individual and assign him to the role AdminUser through role/gridlist page. Login id will be assigned to the individual.
* To create all the individuals with their respective roles mentioned below, the roles should be visible in the role/gridlist. For this, the role should have category 'System' in the role table. With the user with ics role as ROLE_ADMIN, under Advanced tab, go to 'Centre Role' and create a centre_role record for the role for the particular centre.
* Login with the above generated login id. Create an individual and from the role/gridlist page assign him to the role 'ROLE_MB_ADMIN'.
* Login with the above user with role ROLE_MB_ADMIN. Click on the 'MB MANAGEMENT' tab. Click on the '+' button on the bottom of the grid. 'Add record' dialog will pop up. Enter the details and submit. User with specified name, role, centre  and contact details will get created and listed in the grid. LoginId will be generated which will be the same as the password.   
[Top&uarr;](#top)   
***
## [Workflow](#workflow)
* Candidate registers in the marriage board. His record is saved with domainClassName in Attribute table and objectClassName in the AttributeValue table as 'TempProfile'.
* The candidate is either approved or denied by the user with either the role ROLE_MB_SECRETARY or ROLE_MB_ADMIN through pendingApprovals page. His record from the AttributeValue table is deleted and if he is approved then it is added to the MbProfile table. A mail is sent to the candidate with his login id and password. His profileStatus in MbProfile domain is marked as 'STARTED'.
* The candidate logs in with the id and password received by mail and completes his profile and submits it to the marriage board. His profileStatus in the MbProfile domain becomes 'SUBMITTED'.
* User with the role either ROLE_MB_SECRETARY or ROLE_MB_ADMIN sees the profileStatus on the manage page as 'SUBMITTED' and views the profile and marks it as 'COMPLETE' or 'INCOMPLETE' or 'DUPLICATE' or 'REJECTED' which is saved as the profileStatus in the mbProfile domain. He may also delete the profile.
* If the profileStatus is 'INCOMPLETE', a mail is sent to the candidate and he has to login and complete his profile and submit it again.
* When the profileStatus is 'COMPLETE', the workflowStatus is marked as 'UNASSIGNED'. 
* User with role either ROLE_MB_SECRETARY or ROLE_MB_ADMIN assigns the profile to marriage board authority through the manage page using 'Assign' button at the bottom of the grid. Once the profile is assigned, its workflowStatus becomes 'AVAILABLE'.
* A marriage board authority selects the profile in the grid on the manage page and click on the 'Match history' button on the bottom of the grid. The search page is displayed on which a suitable prospect can be searched using the criteria. Prospects grid is displayed at the bottom of the page. One or multiple prospects can be suggested to the candidate. There is also an option to suggest the candidate to the prospect in the same process. Once a prospect is suggested, an entry is made in the MbProfileMatch domain for each match with mbStatus = 'LIMITED PROFILE' and candidateStatus = 'LIMITED PROFILE'.
* The candidate sees the prospects suggested to him in the Prospects grid on the Prospects page when he logs in. Limited profile of the prospect is made available to him. He can view the limited profile and either proceed with or decline with reason the prospect by selecting the prospect and clicking the corresponding button at the bottom of the grid.
* In case there are no prospects displayed on the grid, a button 'Need more prospects' is made visible to the candidate which he/she can click and the entry of this candidate is displayed in the 'Need more Prospects' grid on the personal dashboard of the marriage board authorities.
* If the candidate clicks the proceed button for a prospect, the candidateStatus for that record in the MbProfileMatch domain becomes 'FULL PROFILE' indicating that candidate has requested to view the full profile of the prospect. Marriage board authorities can view the candidateStatus in the 'Requesting Profile' grid on the personal dashboard or can see the candidate request in the Prospects List grid on the search page for the candidate by selecting the candidate profile on the manage page grid and clicking the 'Match history' button at the bottom of the grid. If the candidate has declined a prospect, that too will be visible to the marriage board authority on the same (search) page. Marriage board authority can approve the candidate request or decline it by selecting the record and clicking the corresponding button at the bottom of the grid.
* If the marriage board authority declines the candidate request, the mbStatus in the MbProfileMatch for that record is set to 'DECLINED' and the candidate can see it on the Prospects List grid on the Prospects page when he/she logs in.
* The prospect can also see the limited profile of the candidate on his/her Prospects page and choose to proceed or decline.
* If the marriage board authority approves the candidate request, the mbStatus in the MbProfileMatch for that record is set to 'FULL PROFILE' and the candidate can see it on the Prospects List grid on the Prospects page when he/she logs in. The candidate can now view the full profile of the prospect.
* The candidate may choose to proceed with or decline the prospect. In case the candidate chooses to proceed, the same set of steps are repeated with the next candidateStatus values as 'BOY GIRL MEET', 'PARENTS MEET', 'PROPOSAL AGREED' and workflowStatus values as 'PROPOSED', 'BOYGIRLMEET', 'PARENTSMEET', 'PROPOSALAGREED', 'ANNOUNCE', 'MARRIEDTHRUMB'.
* The marriage board authority can choose to change the workflowStatus of a profile by selecting a profile on the manage page and clicking the 'Status' button at the bottom of the grid.   
[Top&uarr;](#top)   
***
## [Inactivity Consequences](#inactivityconsequences)
* If a candidate registers with the marriage board and is provided with a login id and password, if he does not complete his profile within thirty days of receiving the login id and password, a reminder is sent to him/her after ten, twenty and twenty-eight days and finally if after thirty days the profileStatus of the record in the MbProfile domain is set to 'DELETED'.
* If a prospect is suggested to a candidate and he/she does not take any action within fifteen days, then a reminder is sent to him/her after five, ten and thirteen days and finally if no action is taken then the prospect is autodeclined with the candidateReason as 'No action taken by candidate within reasonable permissible time' after fifteen days. If the candidate proceeds with a prospect and the prospect does not take any action within fifteen days then a reminder is sent to him/her after five, ten and thirteen days and finally the candidate is autodeclined with the candidateReason of prospect as 'No action taken by prospect within reasonable permissible time'.   
[Top&uarr;](#top)   
***
## [Reports](#reports)
* Reports are not displayed to the user with the role ROLE_MB_MEMBER.  
* Users with the role ROLE_MB_SECRETARY can view all reports with the data of his centre.  
* Users with the role ROLE_MB_ADMIN can view all reports with the data of all centres.   
[Top&uarr;](#top)   
***
## [Personal Dashboard](#personaldashboard)
* 'Pending Approvals' and 'Unassigned Candidates' grids are not displayed to the user with the role ROLE_MB_MEMBER. He can view all other grids. All grids display the records which are assigned to him.  
* Users with the role ROLE_MB_SECRETARY can view all the grids with the data of his centre.  
* Users with the role ROLE_MB_ADMIN can view all grids with the data of all centres.   
[Top&uarr;](#top)   
***
## [Customise Candidate Default Sample Picture](#customise-candidate-default-sample-picture)
The candidate's default sample picture can be customised through the page mb/configuration.
[Top&uarr;](#top)   
***