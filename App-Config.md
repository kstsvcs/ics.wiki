Use the bridge to load master data like states, countries, gurus

use the AppAdmin role (from app), to create ICS Instances and then load corresponding centres

ICS server : commsprovider has to be configured to talk to the bridge
Name: FB_CreateNewUser
Type: Firebase
Query: http://localhost:3000
Apikey: 
Uri: http://localhost:3030/fb/users
Base: http://localhost:8080

use the allDevotees tab to enable specified devotees on the app
use STFB (corresponding gsp page) to do the same for multiple icsids
