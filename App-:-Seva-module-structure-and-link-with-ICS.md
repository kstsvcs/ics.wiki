overview : This portal helps one to manage seva by maintaining a chart online where devotee can give their own preference for a seva as per one's availability.

Role 'SevaAdmin' can create a chart for a particular seva weekly for a valid period of times (APP and ICS both the places have this facility)
Role 'SevaOperator' can manage/add/allot services to the devotees who have showed their interest.

Create seva Chart :  got to createSevachartpage -> select 'create a new chart' from dropdown -> give a chart name & other details -> save.
Now for the newly created chart add some seva time slot with valid week days and no of devotees required .

Got to add preference page -> choose a chart -> add devotee for the particular seva slot interested.
Goto allot seva page -> just confirm devotee from given preferences list it will be automatically allotted for that seva.

Notification and SMS need to be implemented.

For the Chart we are using some hard code value :   type ->'SEVA_CHART', category->'SEVA'.

Some assumptions : When we create a chart and chart Items(seva slot) it creates a default seva Instance for the particular chartItem where category-'DEFAULT' which will be visible in app for giving preference by the devotees.

Add preference by admin not working properly but by devotees its working.

In App 'Prepare final chart' shows current month result only.

'Add preference' in app need to be rectified as the data is coming from FB, no link is there to send seva from ICS




