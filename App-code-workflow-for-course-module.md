Login to App with CourseAdmin role.
goto event&Course module -> select course button for your department-> click on '+' button right bottom of the page to create a new course -> give course details and save.
As per FQRoles it will show data :- For Course admion role it will give (Course,Events,camps) link for each department, EventAdmin only can see all events for the department. MasterCourseAdmin can see all mastercourses and topic for the department he belongs to.
 Course can have multiple events. 
 Events can have multiple objectives.
 
`Drawer Links functionality:::::-`
Click on 'courses' link gives courses two ways --
If camp id is provided then it will get all camp courses from ICS and commit to the state, then get all courses from  getters otherwise it will fetch All courses from firebase 'Courses' collection

Click on 'events' link gives events from fireBase 'Events' collection, if courseId is supplied then it will show all events for that course only

'Online courses' - if campId not supplied it will give all courses for centre id='Online course' (hardcoded)from FireBase.
'Camps' - First it will show all camps for the chosen centre from 'Camp' collection, for a selected camp it will give camp courses.
'My Events' - Will show 3 tabs --
--My Registrations - that is from fireBase `Users/${uid}/MyEventParticipations`
--My Participants - that is from Firebase `Users/${uid}/MyEventParticipations`
-- My Camps - that is from `EventRegistrations`).where('userId', '==', uid)

Events By Me will be visible only if logged in user having role of HQA || CVA || LVA || Counsellor||EventAdmin

'My Courses' - will show one tab--
--My Course registrations - that is from firebase `Users/${uid}/MyCourseRegistrations`).doc('AllCourses')

Courses By Me will be visible only if logged in user having role of HQA || CVA || LVA || Counsellor||EventAdmin

'My Camps'- will show
-- My course registration - that is from  firebase `EventRegistrations`).where('userId', '==', uid)
Camp By Me will be visible only if logged in user having role of HQA || CVA || LVA || Counsellor||EventAdmin




























































**Issues** : though i am choosing centre still it's showing pune centre's data