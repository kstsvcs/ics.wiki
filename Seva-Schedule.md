Description - > It is basically to a make chart for a day to manage various seva in the temple.
ROLES - ROLE_SEVA_ADMIN,ROLE_SEVA_USER 
DATA MODEL/PROCEDURE :
 Data base involved- > Chart,ChartItem,Seva,IndividualSeva.
 Two way one can make the chart : 
  1. Day wise adding individual for a particular slot of the chart.
  2. one individual can be added to many slots of the chart for week days  in a date range he/she is available.
 Generic Chart will get saved in Chart(generic is the sense without any specific date)
 slots of the seva get stored in ChartItem.
 
 

Create a generic schedule for all sevas irrespective of days through (seva/createSevaChatVue) page.
Add preference for people/devotee day wise(using seva/addSevaPreference) page
Accept people/devotee from the preference for the seva
Allot people/devotee for the actual seva for a day and email/sms to the devotees as a reminder.
Use Cases : - first create a generic chart-> add preference individually/in bulk ->accept preference -> allot seva -> print.