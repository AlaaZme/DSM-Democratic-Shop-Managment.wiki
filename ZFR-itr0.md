![](https://raw.githubusercontent.com/AlaaZme/DSM-Democratic-Shop-Managment/master/Docs/imageedit_14_6936051189.gif)
# Iteration 0 - Zero Feature Release

## Iteration Goals
  - learn Development needed tools/language fundamentals.
  - Products outline (skelaton).
  - Create initial server.
  - login (insure server working properly)
  - divide work into iterations
  
## Task Management
* [Product Backlog](https://github.com/AlaaZme/DSM-Democratic-Shop-Managment/issues?utf8=%E2%9C%93&q=label%3ABacklog%20is%3AOpen%20)
* [Product open issues](https://github.com/AlaaZme/DSM-Democratic-Shop-Managment/issues?q=is%3Aissue+is%3Aopen)
*  [Bug Report](https://github.com/AlaaZme/DSM-Democratic-Shop-Managment/issues?utf8=%E2%9C%93&q=label%3Abug%20is%3AOpen%20)
* [Project Board link](https://github.com/AlaaZme/DSM-Democratic-Shop-Managment/projects/1)
#### Total Estimation - 23/04/2017
### User Stories 
1. As a Volunteer I can log into the application.   
2. As a Volunteer i can see hot facebook posts in homepage 
3. As a Volunteer I can click on discourse link to enter the discourse forum.
4. As a Volunteer I can click on view schedule to see this month’s work schedule
5. As a Volunteer I can click view contacts to see all volunteers contact info
6. As a Volunteer I can click on suggest a product to suggest a new product for the shop.
7. As a Volunteer I can see all suggested products after click on suggested products.
8. As a Volunteer I can like/dislike/comment on any suggested product in the list.
7. As a Supplier/Admin I must approve products before they are shown in products list
8. As a Supplier/Admin I can delete suggested product.
9. After product passes the required number of likes sends notification to suppliers to order the suggested product (the product status will change automatically in the list small icon) 
10.  As a Shift manager I can create new users.
12. As an Admin I can edit users and give different authentications.
13. As an Admin i can import posts from facebook to be shown on homepage.
14. As an Admin i can send a push notification to all the Volunteers.

## prototype progress 
#### [Download apk file](https://github.com/AlaaZme/DSM-Democratic-Shop-Managment/blob/master/Docs/vvv.apk) (click on download)
The prototype the prototype was built mainly using the technology that is going to be used in the final product, mainly to have our hands down on the programming language and environment that will used,the language we will be using is ionic2 its derived from angular2 but simpler - the main routing in the language is mainly between pages and not components which makes it easier than regular angular 2 (main routing is components) in addition it support ios / andriod platforms. instead of writing two separate codes, lot of documentation and ready components can be found in the ionic 2 official site which makes this language very suitable for our application.
Prototype status:
#### Already released an apk file that consists 
#### [outline ScreenShots](https://drive.google.com/open?id=1Z1UlJhUhv6W3-hkITr32saXb5htyC_5yAbr0Dpc2I30)
1.	Login / create user / edit
2.	Suggest product  / products list
3.	Navigation
4.	Homepage 
5.	Admin’s Panel
6.	Push notification

## version control summary
We already started using the version control we already merged between all the different components  
that are mentioned above using git hub.
we insist on using Visual code for merging !!!.




## Documentation

•	The product is meant mainly to help manage and organize a cooperative supermarket, the target crowed for the products are only the supermarket Volunteers.     
  
•	Download the product from Play store double click it, automatically get installed on the device you must have a username to login ! cannot standalone register admin creates user for you.     
  
•	It is a mobile application usage : click on the menu tab it opens navigation menu choose your operation and have fun!    
     
•	If a bug was discovered please report it to us: use AlaaZme1@live.com or open a bug issue or message us in gitter chat (link in the main README) and we will take care of it.
      
•	We are using github for version control (doing the best we can to keep it up to date) 
we only merge working code (built) so the latest version of the code will be on github 
the server is deployed is heroku (last iteration will be moved to permanent Domain) 
the DB itself is deployed In mLabs more description and links in the future.
(it is a mobile application we need discuss deployment with our mentor).  
      

•	Build Notes : written in ionic2 we use visual code as our IDE  to build and view on console type in the terminal “Ionic Server” -> will open local server at port 8100      
Build Debug Version (.apk) : need to have android studio(android) / Swift IOS (MacBook)  / an emulator to run the Debug the code is :     

1. Remove the cordova-console (rm –cordova console)   
  
2. Type: “Ionic android build” / “Ionic ios build”  -- for release “Ionic android build --release”.  
     
•	Test – will build set of tests (dynamically each time new addition)  to insure correct functionality (too many manual checks take a lot of time to be performed after each release).        

•	ALL releases will be (debug releases) before last iteration will do a final release present it to the client for feedback and last changed (no difference between release and debug version).      
   
•	BUG: there will be in the github a project tab upon entry will see all bug listed in the bug column  as well as done part and in progress ** in order to work on it assign yourself ** and good luck.    
     
## Meeting Summaries
[Google Docs link](https://drive.google.com/open?id=0B_XSkcez-hlYS2R0d0VsOGJNNWs)

## Next [Iter1-MVP](https://github.com/AlaaZme/DSM-Democratic-Shop-Managment/wiki/MVP-itr1)