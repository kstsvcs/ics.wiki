
# A. ROLE Structure
This module is operated by 3 roles(login authenticated role).
Three Roles are 1.VoiceAdmin(ROLE_VOICE_ADMIN),2.EventAdmin(ROLE_EVENT_ADMIN),3.VoiceCounselorAdmin(ROLE_COUNSELOR_ADMIN).
Apart from this each of them has some individual roles(normal roles)
 * Normal roles for VoiceAdmin --> **VOICE**
*  Normal roles for EventAdmin--> **VOICE,EventAdmin**
*  Normal roles for VoiceCounselorAdmin--> **VOICE**

# B. Data Model:

# C.UseCases of Different Roles
 1. VoiceAdmin(_ROLE_VOICE_ADMIN_)-> Mainly assign/create centre to other User
 2. EventAdmin(_ROLE_EVENT_ADMIN_) -> creation of event, view event report,handling eventregistration.
     There are two type of eventregistration
      * Normal event Reg. -- no rules to create event
      * Categorised event Reg.(multiple event reg at once) -- **type **of the event must be '**Categorised**' and **category ** must be **same **for all events.

     Welcome Home policy for candidate is introduced -->
       This policy is introduced to facilitate/concession candidate in reg charges.
       Condition/Criteria for WH policy
            * If (EASY member under Pune) {free charges; return;}
              If (participant is working) {charges need to be paid; return;}
              If (counselor is VOICE counselor || center is Pune center("type" of centre "**IYF_CAPMS**") complying to
               WH policy) {free charges; return;}
               {charges need to be paid;}

       To use this features ,event Admin need to choose isWHApplicable as "**Yes**" at event creation page.

  3. VoiceCounselorAdmin(ROLE_COUNSELOR_ADMIN)-> can assign roles(mainly counsellor role) to other users/individuals under 
     his centre.

_##    Important FAQs_ : 
 Q. How to add relationship for a counsellee by Counsellor ?
 Ans :+1: Go to Counsellee Management tab -> Click on the name of counsellee from the top table -> click edit button -> click add new relation -> fill relationship details (choose 'other' option if relationshipgroup is not availabe in the list and give the  new relationshipgroup name in the coming text box.) -> submit

Q. How to transfer a counsellee to other counsellor ?
Ans :+1:  Go to Counsellee Management tab -> select one counsellee ->click delete counselleeinfo  -> choose transfer to other counsellor ->choose new counsellor -> click delete.