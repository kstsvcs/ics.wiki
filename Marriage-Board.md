# Marriage Board
## Purpose: 
We at Marriage Board are Committed to Finding you the suitable Krishna Counscious Life partner to assist you in your Service to Their Lordships..
***
## Roles related to marriage board:
* ROLE_MB_CANDIDATE
* ROLE_MB_MEMBER
* ROLE_MB_SECRETARY
* ROLE_MB_ADMIN
ROLE_MB_CANDIDATE is assigned to the candidates who register in the marriage board. 
The other three roles are for the marriage board authorities.
***
## Workflow
* Candidate registers in the marriage board. His record is saved with domainClassName in Attribute table and objectClassName in the AttributeValue table as 'TempProfile'.
* The candidate is either approved or denied by the user with either the role ROLE_MB_SECRETARY or ROLE_MB_ADMIN through pendingApprovals page. His record from the AttributeValue table is deleted and if he is approved then it is added to the MbProfile table. A mail is sent to the candidate with his login id and password.
* The candidate logs in with the id and password received by mail and completes his profile and submits it to the marriage board.
* User with the role either ROLE_MB_SECRETARY or ROLE_MB_ADMIN marks the profile either as 'COMPLETE' or 'INCOMPLETE' which is saved as the candidateStatus in the mbProfile domain.
***
## Reports
* Reports are not displayed to the user with the role ROLE_MB_MEMBER.  
* Users with the role ROLE_MB_SECRETARY can view all reports with the data of his centre.  
* Users with the role ROLE_MB_ADMIN can view all reports with the data of all centres.  
***
## Personal Dashboard
* 'Pending Approvals' and 'Unassigned Candidates' grids are not displayed to the user with the role ROLE_MB_MEMBER. He can view all other grids. All grids display the records which are assigned to him.  
* Users with the role ROLE_MB_SECRETARY can view all the grids with the data of his centre.  
* Users with the role ROLE_MB_ADMIN can view all grids with the data of all centres.  
