## Case1 :  Donation Entry

`Donation controller ->` **financeService.updateProfitCenterBudget**
link: http://localhost:8080/ics/donation/entry
## case2 : Donation Modification

Donation controller -> financeService.updateProfitCenterBudget
                    -> financeService.updateBalance
http://localhost:8080/ics/donation/index
## case3 : Donation cancel

Project controller ->financeService.saveCompleteReject.delete
browser link:http://localhost:8080/ics/donation/index
## case4 : Donation Record entry

Donation Record controller -> donationrecordcontroller.donationrecorddata
                           ->Donationrecordcontroller.printDREntry
browser link: http://localhost:8080/ics/donationRecord/list

## case5 : Donation Linking

Donation controller -> matchdummydonor.matchdummydonor
                    ->
## case6 : JV/Contra-updateBudget
`controller : Voucher ->` **budgetUpdate**
