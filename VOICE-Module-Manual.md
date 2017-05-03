**This doc is in markdown language

# A. ROLE structure
This module is operated by 3 roles(login authenticated role).
Three Roles are 1.VoiceAdmin(ROLE_VOICE_ADMIN),2.EventAdmin(ROLE_EVENT_ADMIN),3.VoiceCounselorAdmin(ROLE_COUNSELOR_ADMIN).
Apart from this each of them has some individual roles(normal roles)
 * Normal roles for VoiceAdmin --> **VOICE**
*  Normal roles for EventAdmin--> **VOICE,EventAdmin**
*  Normal roles for VoiceCounselorAdmin--> **VOICE**

# B.UseCases of different Roles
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

       