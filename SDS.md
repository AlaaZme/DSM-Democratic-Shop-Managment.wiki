- [[Introduction Document Goals]]

- [[Main Product Features & Capabilities]]

- [[Related Documentation]]

- [[UML Modeling]]  
 
- [[Deployment Diagram]]

- [[CRC Cards & Class Diagrams]] 
 
- [[Sequence & State Diagrams]]

- [[Persistence]]
- [[Non-functional Requirements]]

- [[Initial Test Plan]]
## Introduction Document Goals
This document will outline in detail the software architecture and design and be guideline to the implementation of our product, for the Project 'DSM - Beshutaf' is a cross platfrom mobile application. This document will provide several views of the system's design in order to facilitate communication and understanding of the system. It intends to capture and convey the significant architectural and design decisions that have been made for this project.

# Products capabilities 
-	login and registration system
-	Add/edit/delete Volunteer
-	Push notifications
-	Suggest a product to be sold
-	Connect to client's forum
-	View all suggested products
-	Vote on suggested products
-	Comment on suggested products
-	View  Work schedule
-	Database that includes all users and product data
## Main Product Features :
**1.	Sign in to the dashboard as an admin.**

The volunteers coordinator will be able to sign in to the service dashboard with supreme permissions. The admin panel  will supply a dedicated features that includes:
-	Add, Edit or delete a volunteer to/from the DB and specify it's specializations.
-	Accept or decline a product that has been promoted by a volunteer to be in the store shelves.
-	Send push notifications to all volunteers.
-	Add a pinned post to be displayed to all.

**2.	Add a suggest for a product to be sold in the store.**

-	Each volunteer can suggest a product to be sold in the store but for it to be sold it has to go throw a vote with all users, meaning how many users think the product is good and should be sold in the store and how many don't.

**3.	Sign in to the dashboard as a volunteer.**

-	View the pinned posts by admins.
-	View products that been promoted and vote on them.

-| | Capability | Capability Description | Risk Level |
-| ------------- | ------------- | ------------- | ------------- |
-| 1  | Add new volunteer  | the system's admin will have the capability to add new volunteers with certain authorizations  | Critical |
-| 2  | Manage products  | Adding or removing a product from the store.  | Medium |
-| 3  | Persistent Database   | One of the primary requirements of the client is the ability to store & manipulate data  | medium  |
-| 4  | Sign-up and Log-In system   | The app is intended for the use of only the organization's volunteers, thus requires user verification  | high  |

## UML Modeling

## Deployment Daiagram

## Class Daiagram
![](https://raw.githubusercontent.com/AlaaZme/DSM-Democratic-Shop-Managment/master/Docs/nomnoml%20(3).png)
## Sequence Daiagram

## Persistence and Web Deployment


### Non-functional Requirements
-	The system is a mobile cross platform system, as required.

-	Only admin creates users

-	REST API 

-	Product usage language in Hebrew  

-	Unique key Phone Number

-	Login connection will not take more than 6 Seconds

|   | Risk | Severity | probability |Response |
|---|------|----------|---|-------|
| 1 | IOS Release | 3 | 3  | Build a modular system that will adapt to changes |
| 2 | Compatibility with DB  | 2 | 1 |Diversity will help us overcome problems |
| 3 | Lack of Time| 3 | 2 | sort features by Priorities and develop in release cycles |
| 4 | New Team | 1| 2 |Diversity will help us overcome problems |
| 5 | Time estimation goes wrong | 3 | 1 | the last two weeks not iteration planned for this purpose |
| 6 | Reallocate DB issues | 3 | 2 | Use Variables for Server Address Not strings & use version control for sync|
| 7 | Link changes | 3 | 2 | Easily changes links in code |
| 8  |Server storage capabilities to store images  takes lot of space | 3 | 2 | The Client already has a paid Domain  |
| 9 | team collabaration| 2 | 2 | Divide mission by skill and prefrence |