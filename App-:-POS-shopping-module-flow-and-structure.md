**Over view :** This portal gives you the facility to order your daily need products online. cash on delivery, online payment both are available.

**POS shop set up from ICS : **
Create a department, an admin individual and assign roles: PoSAdmin, PoSItemAdmin, PoSAppAdmin, PoSShopOwner . 
SendUserDataToFireBase (the shop owner)
From the new user login, create items and then ‘send’ them to the App
Also, login from the app as posshopowner and save shop details and ‘show’ necessary items



`FB collections are used here -> `
1. 'PosShops' -> for storing shops on centre level;
2. 'posItems' -> Store items on department level/shop level
3. 'PosOrders' -> to store order request.

_Log in to app with posAdminCounterSales role to update shop details or hide/show item availability._

_Any user to place online order log in to the App and go to POS module -> choose a shop -> add items to the cart -> go to cart -> place order._

### Instead buying a product this portal also provide some services like vehicle puja etc, here user has to choose a available slot on a particular day. 

**Set up service from ICS :**
From ICS Server, create an item with category=’service’ and code will be the chart name (and send to App)
Also, assign SevaAdmin role to the POSAdmin and create a Chart with the same name as the item code

