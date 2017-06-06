![](https://raw.githubusercontent.com/AlaaZme/DSM-Democratic-Shop-Managment/master/Docs/imageedit_14_6936051189.gif)

# Developers Manual
## Task Management
* [Product Backlog](https://github.com/AlaaZme/DSM-Democratic-Shop-Managment/issues?utf8=%E2%9C%93&q=label%3ABacklog%20is%3AOpen%20)
* [Product open issues](https://github.com/AlaaZme/DSM-Democratic-Shop-Managment/issues?q=is%3Aissue+is%3Aopen)
*  [Bug Report](https://github.com/AlaaZme/DSM-Democratic-Shop-Managment/issues?utf8=%E2%9C%93&q=label%3Abug%20is%3AOpen%20)
* [Project Board link](https://github.com/AlaaZme/DSM-Democratic-Shop-Managment/projects/1)

## Documention
•	If a bug was discovered please report it to us: use AlaaZme1@live.com or open a bug issue or message us in gitter chat (link in the main README) and we will take care of it.

•	We are using github for version control (doing the best we can to keep it up to date) we only merge working code (built) so the latest version of the code will be on github the server is deployed is heroku (last iteration will be moved to permanent Domain) the DB itself is deployed In mLabs more description and links in the future. (it is a mobile application we need discuss deployment with our mentor).

•	Build Notes : written in ionic2 we use visual code as our IDE to build and view on console type in the terminal “Ionic Server” -> will open local server at port 8100
Build Debug Version (.apk) : need to have android studio(android) / Swift IOS (MacBook) / an emulator to run the Debug the code is :

Remove the cordova-console (rm –cordova console)

Type: “Ionic android build” / “Ionic ios build” -- for release “Ionic android build --release”.

•	Test – will build set of tests (dynamically each time new addition) to insure correct functionality (too many manual checks take a lot of time to be performed after each release).

•	ALL releases will be (debug releases) before last iteration will do a final release present it to the client for feedback and last changed (no difference between release and debug version).

•	BUG: there will be in the github a project tab upon entry will see all bug listed in the bug column as well as done part and in progress ** in order to work on it assign yourself ** and good luck.

[link to view](https://drive.google.com/open?id=1Z1UlJhUhv6W3-hkITr32saXb5htyC_5yAbr0Dpc2I30)

### Technologies
#### JavaScript
- Web sockets

### Third party API
#### Facebook groups API. 
- posts

#### One signal API
- push notification

#### RBAC (role based access)
- Learn the RBAC before adding new features