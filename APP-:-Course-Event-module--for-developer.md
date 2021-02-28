**Over view : ** To manage various courses and event where event can be an independent program or can be a part of a course. Individual can register for the course/event. Participant can give online test,Objective and subjective type of exam are supported. For subjective exam participants can upload there answer sheet them self or submit it offline and admin(Evaluator) will upload that. Payment ,attendance ,prasadam all are taken care.

** Setup Requirements/used features  : **  pwa app (vue) with firebase connection.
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
Course 👍 
Events 👍 
Topics 👍 
Resourses 👍 
