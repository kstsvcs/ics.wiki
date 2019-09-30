## Case1 :  Donation Entry

`Donation controller ->` **financeService.updateProfitCenterBudget**

## case2 : Donation Modification

Donation controller -> financeService.updateProfitCenterBudget
                    -> financeService.updateBalance

## case3 : Donation cancel

Project controller ->financeService.saveCompleteReject.delete

## case4 : Donation cancel

Donation Record controller -> donationrecordcontroller.donationrecorddata
                           ->Donationrecordcontroller.printDREntry

## case5 : Donation Linking

Donation controller -> matchdummydonor.matchdummydonor
                    ->
