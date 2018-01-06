This is a nice feature to send SMS and Email with a link from a single dialog that is Combined communication with action(CCWA). Here 'action' refers to that link ,using which one can directly give feedback to ICS easily. Advantage of this feature is this is time saving, cost free and very user friendly for both user and Individuals .
## How it works?
 To understand take ex of Event/gridlist :+1: 
  select an event -> click CCWA button(before that check if email or ph no exist for that event(participant) by clicking CN button.) ->A dialg will open -> Give a category(Ex : INVITE) ->Fill SMS text,Email body etc -> click submit.

This will send SMS and Email to all the event participant with a link for asking feedback.
Now participant can click on that received link and give a feedback about there availability or any concern,response will be directly get stored to ICS and available to ICS user.
For Event/gridlist(from Event grid) --> if a participant give a feed back of a mail/SMS for category **INVITE**,then the response will get stored in participant grid. otherwise for other category it will get store in event details grid.

Note :+1:  Some specific action is there depending on category. If category is INVITE, the participants will be ask for their availability with a message. For other category one can only give a feedback.

New Technology introduced here : Vue.js and vuetify for the UI of the feedback dialog which is very responsive for mobile and computer both.


