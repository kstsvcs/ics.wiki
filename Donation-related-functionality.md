Two types of donation accepted
	-Implicit : When any payment made against a Challan(eg. ROLE_JIVADAYA_ADMIN) it will createa donationRecord with status 'NOT GENERATED'. 
	-Explicit : after filling donation details through donation entry(eg. ROLE_DONATION_EXECUTIVE) form it will generate temorary donationRecord instance with status 'NOT GENERATED'

Above both donation is accepted by ROLE_DUMMY and the status will be changed to 'GENERATED' and create a donation instance.After accepting this a donation instance is created.
Then it is sent to tally and process according to collection type.

logic to get scheme donation Entry page ->>
	on select costcenter it search for scheme using alias of costcentre not costcenter id.

At the time of creating costcenter if department not passed through params it will autocreate(runtime) department with a centre type 'MainCentre' and if no scheme present to that cost center one scheme will be autocreated with the same name of that costcenter and assigned to that department.