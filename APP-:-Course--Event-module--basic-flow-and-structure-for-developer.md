**Over view : ** To manage various courses and event where event can be an independent program or can be a part of a course. Individual can register for the course/event. Participant can give online test,Objective and subjective type of exam are supported. For subjective exam participants can upload there answer sheet them self or submit it offline and admin(Evaluator) will upload that. Payment ,attendance ,prasadam all are taken care.

Flow of Course module :  
Case 1: Course without an event where devotee can register for that and take part on that. it will create IndividualCourse and data sync to ICS.
case 2. Event Without a course where devotee can register for that and take part on that. it will create EventParticipantand data sync to ICS.
Case 3 : Course with some event where devotee can register for that and take part on that. it will create individualCourse andEventParticipantand data sync to ICS

When exam/ test is taken it's happened through Assessment and IndividualAssessment. From app participant can register for and assessment and it will create individualAssessment .Data will get sync with ICS and Vice versa  (Assessment Registration from ICS also possible by the admin onlt and data get sync to FB).


** Setup Requirements/used features  : **  PWA app (vue) with firebase connection.
`how to set up your own fire base connections :  ` Create a firebase project and add cloudfirestore database -> create a service account. Add firebase SDK to your existing vue project. For ref use below link with logged in google account - 
https://firebase.google.com/docs/firestore?authuser=0#implementation_path

Firebase functions are also used.
Data structure used in such a way so that minimum read is required to manipulate/read data.
Sign up process :
1. using phone
2. Using email
3. using google Auth

go to app an click on sign and choose one of the sign in process mention above - if you are a new user you will be asked for your name and choose password.
verify phone/email.

Now when you login to the system as per your role module will be visible to you , here you need CourseAdmin role to manage Course module.

Below terms are used in course module with their meaning explained: 
Course 👍 : Course is a program with some details  i.e. name, instructor, in charge, Venue, startdate,endDate, fees, course materials, prerequsites for the course etc.

Events 👍 : Event is alos a program but it is the physical event happening on a particular day and time . some attribute for event are event name, startdate and time , endDate and time etc. Event participants must be there to attend a event where facility of attendance also taken care

Topics 👍 : A course may consists of a set of topics. i.e. Bhakti Shastri course has BG,NOI,NOD etc. This data are maintained in FB only

Resourses 👍 : Basically its provides study materials/reference for the topics. This data are maintained in FB only

### Event creation with different types and work flow: 
step1 : creating event, three type of event ->public,private,devotee(who has a counsellor id in the metadata of that person) ; step2 : update event step3 : delete event ; step4 : test my event feature.