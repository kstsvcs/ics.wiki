Description - > It is basically to a make chart for a day to manage various seva in the temple.
  
ROLES - ROLE_SEVA_ADMIN,ROLE_SEVA_USER 
DATA MODEL/PROCEDURE :
 Data base involved- > Chart,ChartItem,Seva,IndividualSeva.  
*  Generic Chart will get saved in Chart(generic is the sense without any specific date)
*  slots of the seva get stored in ChartItem.
*  when an individul is added(give preference) it creates seva & IndividualSeva for a particular day/ date ranges.
   
 Two way one can make the chart : 
  1. Day wise adding individual for a particular slot of the chart(using seva/addSevaPreference).
  2. one individual can be added to many slots of the chart for week days  in a date range he/she is available(using seva/addPreferencwsDayWise).

Use Case : 
Step 1: To create a generic schedule for all sevas(slots) irrespective of days go to seva/createSevaChatVue page --> 
Enter chart name and other details(optional) --> add chart item/slots clicking ADD seva Slot button.

Step 2 : To give preference individual wise go to seva/addPreferencwsDayWise --> choose an individual(if not found in the system it will create new one)-->choose date ranges --> choose week day/days available --> select slots interested ---> submit.
   To give preference day wise go to seva/addSevaPreference --> click '+' button --> choose individual.
The status for individualSeva in preference state is  'PREFERENCE_GIVEN'

Step 3: To accept devs from the given preferences, Go to seva/addSevaPreference click in the cell of interested devoteesb --> open a dialog --> click accept.

Step 4:  To allot a devotee for seva/make the final chart go to seva/finalSevaChart. click on the interested devs cell then click accept button. you can reject one from seva doing the same on clicking in the cell of alloted seva column.
Email can be sent after selecting the devotees -- > click Email......

 Now click Print/Show to print the chart.
 
