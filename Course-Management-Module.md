# Course Management Module
#### [Top](#top)ics covered
[Purpose](#purpose)   
[About the Course Management Module](#about-the-course-management-module)   
[Roles and Rights](#roles-and-rights)   
[Creating a Department](#creating-a-department)   
[Creating Individual Admin and Assigning to Role](#creating-individual-admin-and-assigning-to-role)   
[Creating Course Admin by Individual Admin](#creating-course-admin-by-individual-admin)   
[Assigning Individual to Course Admin Role by System Admin](#assigning-individual-to-course-admin-role-by-system-admin)   
[Creating a MasterCourse](#creating-a-masterCourse)   
[Creating a Course](#creating-a-course)   
[Assigning Course Manager and Course Coordinator for the Course](#assigning-course-manager-and-course-coordinator-for-the-course)   
[Viewing Course Manager and Course Coordinator for the Course](#viewing-course-manager-and-course-coordinator-for-the-course)   
[Assigning Coordinators for the Course](#assigning-coordinators-for-the-course)   
[Viewing Coordinators for the Course](#viewing-coordinators-for-the-course)   
[Adding Instructors for the Course](#adding-instructors-for-the-course)   
[Updating Instructors for the Course](#updating-instructors-for-the-course)   
[Adding Content for the Course](#adding-content-for-the-course)   
[Updating Content for the Course](#updating-content-for-the-course)   
[Adding Individuals for the Course](#adding-individuals-for-the-course)    
[Making Payment for the Course](#making-payment-for-the-course)   
[Exporting Individuals](#exporting-individuals)   
[Sending SMS/Email to the Individuals for the Course](#sending-sms-email-to-the-individuals-for-the-course)   
[Printing the Payments](#printing-the-payments)   
[Adding Events](#adding-events)   
[Updating Event](#updating-event)   
[Deleting Event](#deleting-event)   
[Downloading Attendance Sheet for the Event](#downloading-attendance-sheet-for-the-event)   
[Uploading Attendance Sheet for the Event](#uploading-attendance-sheet-for-the-event)   
[Uploading Event Participant from Individual Course](#uploading-event-participant-from-individual-course)   
[Deleting Event Participant(s)](#deleting-event-participants)   
[Marking the Event Participant(s) as Invited](#marking-the-event-participants-as-invited)   
[Marking the Event Participant(s) as Confirmed](#marking-the-event-participants-as-confirmed)   
[Marking the Event Participant(s) Apologies](#marking-the-event-participants-apologies)   
[Marking the Event Participant(s) as Attended](#marking-the-event-participants-as-attended)   
[Marking the Event Participant(s) as Absent](#marking-the-event-participants-as-absent)   
[Updating Comments for the Event Participant(s)](#updating-comments-for-the-event-participants)   
[Adding Assessment](#adding-assessment)   
[Updating Assessment](#updating-assessment)   
[Adding IndividualAssessment](#adding-individualassessment)   
[Updating IndividualAssessment](#updating-individualassessment)   
[Setting Assessment Date, Comments and Status for IndividualAssessment](#setting-assessment-date-comments-and-status-for-individualassessment)   
[Uploading Score Sheet](#uploading-score-sheet)   
[Downloading Score Sheet](#downloading-score-sheet)   
[Data Model](#data-model)   
***
   
## [Purpose](#purpose)
To manage courses and related activities    
    [Top&uarr;](#topics-covered)   
***
## [About the Course Management Module](#about-the-course-management-module)
MasterCourse is the main course under which a course is defined. For ex., IDC can be a master course and 'IDC April' can be a course. The classes held under a course are termed as Events. For ex, the class held on 1st April at 10.00 am is an event under the 'IDC April' course. Individuals registered for the course are listed in the Individual List for the course.    
   
The course related activities like creating mastercourse, adding individuals to course, adding the assessment related records are done by the course admin. The individuals are assigned to this role who can then login and perform the activities related to their role.   

The system admin creates an individual and assigns him to the role Individual Admin. The Individual Admin in turn creates all other individuals required. The system admin assigns the individuals to required roles.   
   
The individuals with the role CourseAdmin may belong to a different departments in the temple for which they can access the course module. For ex., a person in the deity department can access the courses in his own department. Department is created in the system by the system administrator who also creates individuals to use the course module and assigns them to the CourseAdmin role.      
    [Top&uarr;](#topics-covered)   
***
## [Roles and Rights](#roles-and-rights)
### Course Admin
CRUD operations on Master Course, Course, Instructor, Content, Assessment, Individual Assessment, Individual for Course, Event for Individual   
    [Top&uarr;](#topics-covered)   
***
## [Creating a Department](#creating-a-department)
1. Login as system admin.   
2. Go to Centre tab.   
3. Select the centre from the Centre gridlist and click on the '+' button at the bottom of the Department List grid.   
4. Enter the department name and other details on the dialog opened. Select the cost center and submit.   
    [Top&uarr;](#topics-covered)   
***
## [Creating Individual Admin and Assigning to Role](#creating-individual-admin-and-assigning-to-role)
First we create an individual and then assign him to the role.   
System admin creates Individual Admin. The Individual Admin creates all other required individuals who are then assigned to respective roles by the system admin.   
1. Login as system admin.   
2. Go to the Individual tab and click on the Create button.   
3. Enter the details of the individual and click Create. The individual will be created.   
4. Go to Role tab.   
5. Select the role IndividualAdmin from the Role list.   
6. Click on the AssignIndividual button at the bottom of the grid.   
7. On the opened 'Add Role to Individual' dialog, enter the Individual created in step #3 above and Department and click the Assign button.   
The individual will be assigned to the role IndividualAdmin and a login id will be given. The individual admin can use this login id and same password to create more individuals for the course module.    
    [Top&uarr;](#topics-covered)   
***
## [Creating Course Admin by Individual Admin](#creating-course-admin-by-individual-admin)
1. Login as Individual Admin.    
2. Click on Individual->Create.   
3. Enter the required details and click the Create button.    
    [Top&uarr;](#topics-covered)   
***
## [Assigning Individual to Course Admin Role by System Admin](#assigning-individual-to-course-admin-role-by-system-admin)
1. Login as system admin.   
2. Select the role CourseAdmin from the Role list.   
3. Click on the AssignIndividual button at the bottom of the grid.   
4. On the opened 'Add Role to Individual' dialog, enter the Individual created above and Department and click the Assign button.   
The individual will be assigned to the role CourseAdmin and a login id will be given. The course admin can use this login id and same as password to access the course module.    
    [Top&uarr;](#topics-covered)   
***
## [Creating a MasterCourse](#creating-a-masterCourse)
Master Course can be created in 2 ways:   
**By Adding Record**   
1. Login with the role Course Admin.   
2. Click on the MasterCourse link on the Course page.   
3. Click on the + button at the bottom of the Master Course List grid.   
4. Enter the details on the Add Record dialog and click Submit.    
   
**Bulk Upload**   
1. Login with the role Course Admin.   
2. Click on the MasterCourse link on the Course page.   
3. Click on the 'Choose File' button for 'Bulk Upload' at the bottom of the page.   
4. Select the file and click on the Open button on the dialog.   
5. Click the 'Upload Master Course' button.    
    [Top&uarr;](#topics-covered)   
***
## [Creating a Course](#creating-a-course)
Course can be created in 2 ways:   
**By Adding Record**   
1. Login with the role Course Admin.   
2. Click on the + button at the bottom of the Course List grid.   
3. Enter the details on the Add Record dialog and click Submit.    
   
**Bulk Upload**   
1. Login with the role Course Admin.   
2. Click on the 'UploadCourse' button at the bottom of the Course List grid.   
3. Select the file and click on the 'Upload' button on the dialog.   
    [Top&uarr;](#topics-covered)   
***
## [Assigning Course Manager and Course Coordinator for the Course](#assigning-course-manager-and-course-coordinator-for-the-course)   
1. Login with the role Course Admin.   
2. Select a course from the Course List grid.
3. Click on the Assign button at the bottom of the grid.
4. Enter the Course Manager and Course Coordinator on the dialog opened and click the Assign button on the dialog.   
    [Top&uarr;](#topics-covered)   
***
## [Viewing Course Manager and Course Coordinator for the Course](#viewing-course-manager-and-course-coordinator-for-the-course)   
1. Click on the MasterCourse link on the Course page.   
2. Select Master Course in the Master Course List grid.   
3. Select the Course in the Course List grid.   
The Course Manager and Course Coordinator will be listed in the 'Instructor List for the Course' grid.      
    [Top&uarr;](#topics-covered)   
***
## [Assigning Coordinators for the Course](#assigning-coordinators-for-the-course)   
1. Login with the role Course Admin.   
2. Click on the MasterCourse link on the Course page.   
3. Select a course from the Course List grid.
4. Click on the AC button at the bottom of the grid.
5. On the 'Add Coordinator' dialog opened, select the role(s) and enter the Individual and click the Submit button.   
    [Top&uarr;](#topics-covered)   
***
## [Viewing Coordinators for the Course](#viewing-coordinators-for-the-course)   
1. Click on the MasterCourse link on the Course page.   
2. Select Master Course in the Master Course List grid.   
3. Select the Course in the Course List grid.   
The Coordinator(s) will be listed in the 'Instructor List for the Course' grid.      
    [Top&uarr;](#topics-covered)   
***
## [Adding Instructors for the Course](#adding-instructors-for-the-course)
1. Login with the role Course Admin.   
2. Click on the MasterCourse link on the Course page.   
3. Select Master Course in the Master Course List grid.   
4. Select the Course in the Course List grid.   
There are two ways to add instructors:   
a. Click the + button at the bottom of the Instructor List grid, add details on the 'Add New Instructor' dialog opened and click Submit.   
b. Click the 'ByRole' button at the bottom of the Instructor List grid, select the role(s) in the dialog opened and click Submit.   
    [Top&uarr;](#topics-covered)   
***
## [Updating Instructors for the Course](#updating-instructors-for-the-course)
1. Login with the role Course Admin.   
2. Click on the MasterCourse link on the Course page.   
3. Select Master Course in the Master Course List grid.   
4. Select the Course in the Course List grid.   
5. Select the Instructor in the Instructor List grid.   
6. Click on the Update (pencil) button at the bottom of the grid, make the modifications and click save button at the bottom of the grid.    
    [Top&uarr;](#topics-covered)   
***
## [Adding Content for the Course](#adding-content-for-the-course)
1. Login with the role Course Admin.   
2. Click on the MasterCourse link on the Course page.   
3. Select Master Course in the Master Course List grid.   
4. Select the Course in the Course List grid.   
5. Click the + button at the bottom of the Content List grid, add details on the dialog opened and click Submit.    
    [Top&uarr;](#topics-covered)   
***
## [Updating Content for the Course](#updating-content-for-the-course)
1. Login with the role Course Admin.   
2. Click on the MasterCourse link on the Course page.   
3. Select Master Course in the Master Course List grid.   
4. Select the Course in the Course List grid.   
5. Select the Content in the Content List grid.  
6. Click on the Update (pencil) button at the bottom of the grid, make the modifications and click save button at the bottom of the grid.   
    [Top&uarr;](#topics-covered)   
***
## [Adding Individuals for the Course](#adding-individuals-for-the-course)   
Login with the role Course Admin or Registration Coordinator.   
Individuals attending the course can be added in 5 ways:   
**Adding record using the + button on the grid**   
1. Select the Course in the Course List grid.   
2. Click on the + button at the bottom of the grid.   
3. Enter the details on the dialog and click submit.   
   
**By ics id**   
1. Select the Course in the Course List grid.   
2. Click on the ByIcsid button at the bottom of the grid.   
3. Enter comma separated ics ids in the text area on the dialog and click submit.   
   
**By Role**   
1. Select the Course in the Course List grid.   
2. Click on the ByRole button at the bottom of the grid.   
3. Select the role(s) from the Role(s) list on the dialog and click submit.   
   
**By Individual**   
1. Select the Course in the Course List grid.   
2. Click on the ByIndividual button at the bottom of the grid.   
3. Enter individual name in the text box on the dialog and click submit.    
   
**Bulk Upload**   
1. Click on the Choose File button for 'Bulk Upload IndividualCourse' at the bottom of the page.   
2. Select the file and click on the Open button on the dialog.   
3. Click the UploadIndCourse button.    
    [Top&uarr;](#topics-covered)   
***
## [Making Payment for the Course](#making-payment-for-the-course) 
1. Login with the role Course Admin or Payment Coordinator.   
2. Select the course in the 'Course List' grid.   
3. Select the individuals in the 'Individuals Course List' grid and click the Pay button at the bottom of the grid.   
4. Enter the details on the Payment Reference dialog and click the Submit button.   
    [Top&uarr;](#topics-covered)   
***
## [Exporting Individuals](#exporting-individuals)
1. Select the course in the course list grid.    
2. Select the individuals in the 'Individuals Course List' grid and click the Export button at the bottom of the grid.   
    [Top&uarr;](#topics-covered)   
***
## [Sending SMS/Email to the Individuals for the Course](#sending-sms-email-to-the-individuals-for-the-course)
1. Select the Individuals in the 'Individuals Course List' grid and click on the SMS/EMAIL button.   
2. Enter the details on the dialog opened and click the Send button.   
    [Top&uarr;](#topics-covered)   
***
## [Printing the Payments](#printing-the-payments)
1. Login with the role Course Admin or Payment Coordinator.   
2. Select Course from the Course List grid.   
3. Select the Individual from the 'Individuals Course List' grid.   
4. Select the Payment in the Payment(s) List grid.   
5. Click on the Print button at the bottom of the grid.   
    [Top&uarr;](#topics-covered)   
***
## [Adding Events](#adding-events)
Login with the role Course Admin.   
Events can be added in two ways:   
**By adding Record**   
1. Select the Course in the Course List grid.   
2. Click on the + button at the bottom of the Event List grid.   
3. Enter the details on the 'Create New Event' dialog and click Submit.    
   
**Bulk Upload**   
1. Select the Course in the Course List grid.   
2. Click on the UploadEvent button at the bottom of the Event List grid.   
3. Select the csv file and upload.   
    [Top&uarr;](#topics-covered)   
***
## [Updating Event](#updating-event)
1. Login with the role Course Admin.   
2. Select the Course in the Course List grid.   
3. Select Event in the Event List grid.   
4. Click on the update (pencil) button at the bottom of the grid.   
5. Modify the fields and click the save button at the bottom of the grid.    
    [Top&uarr;](#topics-covered)   
***
## [Deleting Event](#deleting-event)
1. Login with the role Course Admin.   
2. Select the Course in the Course List grid.   
3. Select Event in the Event List grid.   
4. Click on the delete button at the bottom of the grid.   
    [Top&uarr;](#topics-covered)   
***
## [Downloading Attendance Sheet for the Event](#downloading-attendance-sheet-for-the-event)
1. Login with the role Attendance Coordinator or Course Admin.   
2. Select the Course in the Course List grid.   
3. Select Event in the Event List grid.   
4. Click the DA button at the bottom of the grid.    
    [Top&uarr;](#topics-covered)   
***
## [Uploading Attendance Sheet for the Event](#uploading-attendance-sheet-for-the-event)
1. Login with the role Attendance Coordinator or Course Admin.   
2. Select the Course in the Course List grid.   
3. Select Event in the Event List grid.   
4. Click the UA button at the bottom of the grid.   
5. Select the csv file and upload.   
    [Top&uarr;](#topics-covered)   
***
## [Uploading Event Participant from Individual Course](#uploading-event-participant-from-individual-course)
A. If Individuals for course are selected and Events are also selected, then the selected individuals for course are added to the selected events.   
B. If Individuals for course are selected and Event is not selected, then the selected individuals for course are added to all the listed events.   
C. If Individuals for course are not selected and Events are selected, then all the listed individuals for course are added to the selected events.   
   
1. Login with the role Registration Coordinator or Course Admin.   
2. Select the Course in the Course List grid.   
3. Select Event in the Event List grid.   
4. Click the UEP button at the bottom of the grid.    
    [Top&uarr;](#topics-covered)   
***
## [Deleting Event Participant(s)](#deleting-event-participants)
1. Login with the role Registration Coordinator or Course Admin.   
2. Select the Course in the Course List grid.   
3. Select Event in the Event List grid.   
4. Select the Event Participant(s) in the Event Participant List grid.   
5. Click the delete button at the bottom of the grid.   
    [Top&uarr;](#topics-covered)   
***
## [Marking the Event Participant(s) as Invited](#marking-the-event-participants-as-invited)
1. Login with the role Attendance Coordinator or Course Admin.   
2. Select the Course in the Course List grid.   
3. Select Event in the Event List grid.   
4. Select the Event Participant(s) in the Event Participant List grid.   
5. Click the Inv button at the bottom of the grid.   
    [Top&uarr;](#topics-covered)   
***
## [Marking the Event Participant(s) as Confirmed](#marking-the-event-participants-as-confirmed)
1. Login with the role Attendance Coordinator or Course Admin.   
2. Select the Course in the Course List grid.   
3. Select Event in the Event List grid.   
4. Select the Event Participant(s) in the Event Participant List grid.   
5. Click the Conf button at the bottom of the grid.   
    [Top&uarr;](#topics-covered)   
***
## [Marking the Event Participant(s) Apologies](#marking-the-event-participants-apologies)
1. Login with the role Attendance Coordinator or Course Admin.   
2. Select the Course in the Course List grid.   
3. Select Event in the Event List grid.   
4. Select the Event Participant(s) in the Event Participant List grid.   
5. Click the Apo button at the bottom of the grid.   
    [Top&uarr;](#topics-covered)   
***
## [Marking the Event Participant(s) as Attended](#marking-the-event-participants-as-attended)
1. Login with the role Attendance Coordinator or Course Admin.   
2. Select the Course in the Course List grid.   
3. Select Event in the Event List grid.   
4. Select the Event Participant(s) in the Event Participant List grid.   
5. Click the Att button at the bottom of the grid.   
    [Top&uarr;](#topics-covered)   
***
## [Marking the Event Participant(s) as Absent](#marking-the-event-participants-as-absent)
1. Login with the role Attendance Coordinator or Course Admin.   
2. Select the Course in the Course List grid.   
3. Select Event in the Event List grid.   
4. Select the Event Participant(s) in the Event Participant List grid.   
5. Click the Abs button at the bottom of the grid.    
    [Top&uarr;](#topics-covered)   
***
## [Updating Comments for the Event Participant(s)](#updating-comments-for-the-event-participants)
1. Login with the role Attendance Coordinator or Course Admin.   
2. Select the Course in the Course List grid.   
3. Select Event in the Event List grid.   
4. Select the Event Participant(s) in the Event Participant List grid.   
5. Click the Comm button at the bottom of the grid.   
6. Enter the comments in the dialog opened and submit.    
    [Top&uarr;](#topics-covered)   
***
## [Adding Assessment](#adding-assessment)
1. Login with the role Assessment Coordinator or Course Admin.   
2. Click on the MasterCourse link on the Course page.   
3. Select Master Course in the Master Course List grid.   
4. Select the Course in the Course List grid.   
5. Click the + button at the bottom of the Assessment List grid.   
6. Enter the details on the dialog opened and click submit.   
    [Top&uarr;](#topics-covered)   
***
## [Updating Assessment](#updating-assessment)
1. Login with the role Assessment Coordinator or Course Admin.   
2. Click on the MasterCourse link on the Course page.   
3. Select Master Course in the Master Course List grid.   
4. Select the Course in the Course List grid.   
5. Select the Assessment in the Assessment List grid.   
6. Click the update (pencil) button at the bottom of the grid.   
7. Modify the fields and click the save button at the bottom of the grid.   
    [Top&uarr;](#topics-covered)   
***
## [Adding IndividualAssessment](#adding-individualassessment)
1. Login with the role Assessment Coordinator or Course Admin.   
2. Click on the MasterCourse link on the Course page.   
3. Select Master Course in the Master Course List grid.    
4. Select the Course in the Course List grid.    
5. Select the Assessment in the Assessment List grid.   
There are two ways of adding the IndividualAssessment:   
**Adding Record**  
Click the + button at the bottom of the IndividualAssessment List grid, enter the details on the dialog opened and click submit.   
**Uploading IndividualAssessment from Assessment**   
Click the UIA button at the bottom of the Assessment List grid and enter the Individuals.   
    [Top&uarr;](#topics-covered)   
***
## [Updating IndividualAssessment](#updating-individualassessment)
1. Login with the role Assessment Coordinator or Course Admin.   
2. Click on the MasterCourse link on the Course page.   
3. Select Master Course in the Master Course List grid.   
4. Select the Course in the Course List grid.   
5. Select the Assessment in the Assessment List grid.   
6. Select the IndividualAssessment in the IndividualAssessment List grid.    
7. Click the update (pencil) button at the bottom of the grid.   
8. Modify the fields and click the save button at the bottom of the grid.    
    [Top&uarr;](#topics-covered)   
***
## [Setting Assessment Date, Comments and Status for IndividualAssessment](#setting-assessment-date-comments-and-status-for-individualassessment)
1. Login with the role Assessment Coordinator or Course Admin.   
2. Click on the MasterCourse link on the Course page.   
3. Select Master Course in the Master Course List grid.   
4. Select the Course in the Course List grid.   
5. Select the Assessment in the Assessment List grid.   
6. Select the IndividualAssessment in the IndividualAssessment List grid.   
Assessment Date, Comments and Status can be set for IndividualAssessment by clicking the setAD, setComm and setStatus buttons respectively at the bottom of the grid and entering details in the dialog opened and clicking Submit.   
    [Top&uarr;](#topics-covered)   
***
## [Uploading Score Sheet](#uploading-score-sheet)
1. Login with the role Assessment Coordinator or Course Admin.   
2. Choose csv file with Column Sequence-> IcsId, AssessmentName, Individual, Language, AssessmentDate, Score, ScoreCode, CertificateCode, CertificateComments, Comments, Status, Cert.Issued.   
3. Click the Upload Score button.   
    [Top&uarr;](#topics-covered)   
***
## [Downloading Score Sheet](#downloading-score-sheet)
1. Login with the role Assessment Coordinator or Course Admin.   
2. Select the Assessment from Assessment grid.   
3. Click on the DS button at the bottom of the grid. Score sheet will be displayed for printing.     
    [Top&uarr;](#topics-covered)   
***
## [Data Model](#data-model)
**Course tab**: It shows the following grids, data models of which are as follows:   
A. _Course List_:   
* Name: (String max 255 chars, not nullable) Course name.   
* Description: (String max 255 chars, not nullable) Course description.   
* Type: (String max 255 chars, not nullable) Course type - user can set a type for the courses, for ex., based on language, location, frequency, instructor etc.   
* Category: (String max 255 chars, not nullable) Course type - user can set a type for the courses, for ex., based on language, location, frequency, instructor etc.   
* MasterCourse: (MasterCourse, nullable) MasterCourse for the course. Selected from the list of master courses while adding the course.   
* StartDate: (DateTime, nullable) Date and time when the course starts.   
* EndDate: (DateTime, nullable) Date and time when the course ends.   
* Code: (String max 255 chars, nullable) Course code.   
* Fees: (Decimal 19.2, nullable) Course fees.   
* Charges: (Decimal 19.2, nullable) Charges for the Course. Can be registration charges or any other charges.   
* CourseMaterialCharges: (Decimal 19.2, nullable) Charges for the Course Material.   
* PrasadamCharges: (Decimal 19.2, nullable) Charges for the Prasadam.   
* Total: Total of Fees, Charges, CourseMaterialCharges and PrasadamCharges.   
* PrereqBooks: (Book, nullable) Prerequisite for taking up the course. Can be assigned using the 'PreReq' button at the bottom of the grid after adding the course.   
* PrereqCourses: (Course, nullable) Prerequisite for taking up the course. Can be assigned using the 'PreReq' button at the bottom of the grid after adding the course.   
* Instructor: (Individual, nullable) Instructor for the course.   
* Status: (String max 255 chars, nullable) Status can be one of 'ACTIVE', 'INACTIVE', 'DELETED'. Status is ACTIVE if the course is not yet complete (end date not yet passed). It is INACTIVE if the course is completed (end date passed). Can be marked as DELETED (for soft delete).   
* Department: (Department, nullable) Department of the user who creates the course. Automatically populated.   
* PreReq: (Button) Selecting a course from the grid and clicking on this button opens a dialog in which the user can select Books and Courses which are prerequisite for taking up the course.   
* Assign: (Button) Selecting a course from the grid and clicking on this button opens a dialog in which the user can select the Course manager and Course coordinator.   
* UploadCourse: (Button) User can upload courses in bulk by clicking on this button. A csv file with data in the following format can be uploaded by the user - File format(.csv) coloumn seuence => Id(optional), Name, Description, Type, Category, MasterCourse, MasterCourseCode, StartDate, EndDate, CourseCode, Fees, Charges, CourseMaterialCharges, PrasadamCharges, PrereqBooks, PrereqBookids, PrereqCourses, PrereqCourseIds, Instructor, InstructorIcsId, Status.   
   
B. _IndividualCourse List for Course_:   
* IcsId: (Integer, nullable) IcsId of the Individual.   
* Name: (String max 255 chars, not nullable) Individual name.   
* Gender: (nullable) Individual Gender.   
* Phone: (String max 255 chars, nullable) Individual Phone.   
* Email: (String max 255 chars, nullable) Individual Email.   
* Ref#: (String max 255 chars, nullable) ??.   
* RegDate: (DateTime, nullable) Date and time of registraion.   
* Category: (String max 255 chars, nullable) Can be STUDENT or TEACHER.   
* CourseMaterialStatus: (String max 255 chars, nullable) Whether the course material is available for the course, and if available, whether the course material is received or not.   
* PrasadamStatus: (String max 255 chars, nullable) Whether prasadam is arranged for the course, and if arranged, whether it is opted by the individual or not.   
* PaymentStatus: (String max 255 chars, nullable) Whether the payment is done, not done or partially done.   
* CompletionStatus: (String max 255 chars, nullable) Whether the individual has completed the course.   
* Status: (String max 255 chars, nullable) Status can be one of 'ACTIVE', 'INACTIVE', 'DELETED'. Status is ACTIVE if the individual has registered for the course. It is INACTIVE if the course is completed (end date passed). Can be marked as DELETED (for soft delete) ??.   
* Remarks: (String max 255 chars, nullable) Can be any string.   
* ByIcsid: (Button) Clicking this button opens a dialog through which individuals can be added to the course by icsid.   
* ByRole: (Button) Clicking on this button opens a dialog through which custom role can be selected. Individuals can be assigned to custom roles, selecting which all individuals for that role can get added as individuals for course.   
* ByIndividual: (Button) Clicking this button opens a dialog through which individuals can be added to the course by name / contact number.   
* Pay: (Button) Button for making payment by the individual for the course. Clicking this button opens a dialog through which payment details can be entered and submitted.   
* Status: (Button) Clicking this button opens a dialog through which CourseMaterialStatus, CourseMaterialComments, PrasadamStatus, PrasadamComments, PaymentStatus, PaymentComments, CompletionStatus, CompletionComments, Status and Remarks can be updated for the IndividualCourse.   
* Export: (Button) Clicking this button exports all the records displayed in the grid.   
* SMS: (Button) Clicking this button opens a dialog through which sms can be sent to the selected individuals.   
* EMAIL: (Button) Clicking this button opens a dialog through which email can be sent to the selected individuals.   
   
C. _Payment(s) for Individual_:    
* Amount: (BigDecimal) Amount paid by the selected individual.   
* Mode: () Mode of payment - Can be one of 'AgainstDonation', 'Card', 'Cash', 'Cheque', 'DirectDeposit', 'ECS', 'Kind', 'NEFT', 'ONLINE', 'RTGS', 'Transfer'   
* Details: () Details of the payment made.   
* Date: () Date of payment   
* Reference: () Auto generated reference number   
      
D. _Event List_:   
* Title: () Title of the Event   
* Venue: () Venue for the Event   
* StartDate: () Start date and time of the Event   
* End Date: () End date and time of the Event   
* Contact Person: () Contact person for the Event   
   
E. _Event Participant List_:   
* IcsId: () IcsId of the Event Participant   
* Name: () Name of the Event Participant   
* Gender: () Gender of the Event Participant   
* DoB: () DoB of the Event Participant   
* Family: () Family of the Event Participant   
* Counsellor: () Counsellor of the Event Participant   
* Invited: () Whether the Event Participant is invited for the Event   
* Confirmed: () Whether the Event Participant has confirmed his/her attendance for the Event   
* Attended: () Whether the Event Participant has attended the Event   
* Comments: () Can be any text   
* RegCode:   
* Role:   
* RCS:   
    [Top&uarr;](#topics-covered)   
***