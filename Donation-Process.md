Two types of donation accepted
	-Implicit : When any payment made against a Challan(eg. ROLE_JIVADAYA_ADMIN) it will createa donationRecord with status 'NOT GENERATED'. 
	-Explicit : after filling donation details through donation entry(eg. ROLE_DONATION_EXECUTIVE) form it will generate temorary donationRecord instance with status 'NOT GENERATED'

Above both donation is accepted by ROLE_DUMMY and the status will be changed to 'GENERATED' and create a donation instance.After accepting this a donation instance is created.
Then it is sent to tally and process according to collection type.