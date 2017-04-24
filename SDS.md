- [[Introduction Document Goals|https://github.com/AlaaZme/DSM-Democratic-Shop-Managment/wiki/SDS#introduction-document-goals]]
- [[Main Product Features & Capabilities|Main Product Features & Capabilities|https://github.com/AlaaZme/DSM-Democratic-Shop-Managment/wiki/SDS#products-capabilities ]]
- [[Related Documentation|https://github.com/AlaaZme/DSM-Democratic-Shop-Managment/wiki/SDS#related-documentation]]
- [[UML Modeling|https://github.com/AlaaZme/DSM-Democratic-Shop-Managment/wiki/SDS#uml-modeling]]  
   - [[Deployment Diagram|https://github.com/AlaaZme/DSM-Democratic-Shop-Managment/wiki/SDS#deployment-daiagram]]
   - [[CRC Cards & Class Diagrams|https://github.com/AlaaZme/DSM-Democratic-Shop-Managment/wiki/SDS#class-diagram]] 
   - [[Sequence & State Diagrams|https://github.com/AlaaZme/DSM-Democratic-Shop-Managment/wiki/SDS#sequence-daiagram]]
- [[Persistence| https://github.com/AlaaZme/DSM-Democratic-Shop-Managment/wiki/SDS#presistance-daiagram]]
- [[Non-functional Requirements| https://github.com/AlaaZme/DSM-Democratic-Shop-Managment/wiki/SDS#non-functional-requirements]]
- [[Initial Test Plan| https://github.com/AlaaZme/DSM-Democratic-Shop-Managment/wiki/SDS#initial-test-plan]]

## Introduction Document Goals
This document will outline in detail the software architecture and design and be guideline to the implementation of our product, for the Project 'DSM - Beshutaf' is a cross platfrom mobile application. This document will provide several views of the system's design in order to facilitate communication and understanding of the system. It intends to capture and convey the significant architectural and design decisions that have been made for this project.

## Products capabilities 
-	login and registration system

     Risk : A user is regestered with wrong authentication so he could do thing he is not supposed to

-	Add/edit/delete Volunteer

     Risk : Adding and deleting volunteers is an admin only feature

-	Push notifications

     Risk : Only an admin can send push notifications

-	Suggest a product to be sold

     Risk : anyone can suggest a product to be sold even suppliers

-	Connect to client's forum

     Risk : any USER(admin/volunteer) can access the client's forum

-	View all suggested products

     Risk : anyone can view suggested products

-	Vote on suggested products

     Risk : anyone can vote on a suggested product

-	Comment on suggested products

     Risk : anyone can comment on a suggested product

-	View  Work schedule

     Risk : any admin or volunteer can view the work schedule

## Main Product Features 
**1.	Sign in to the dashboard as an admin.**

The volunteers coordinator will be able to sign in to the service dashboard with supreme permissions. The admin panel  will supply a dedicated features that includes:
- Add, Edit or delete a volunteer to/from the DB and specify it's specializations.
- Accept or decline a product that has been promoted by a volunteer to be in the store shelves.
- Send push notifications to all volunteers.
- Add a pinned post to be displayed to all.

**2.	Add a suggest for a product to be sold in the store.**

- Each volunteer can suggest a product to be sold in the store but for it to be sold it has to go throw a vote with all users, meaning how many users think the product is good and should be sold in the store and how many don't.

**3.	Sign in to the dashboard as a volunteer.**

- View the pinned posts by admins.
- View products that been promoted and vote on them.

## Related Documentation

- [[Risk Management]]
- [[User Manual]]
- [[SDS Review Summary]]

## UML Modeling

### Deployment Daiagram
**The Deployment Diagram Purpose:** The Deployment Diagram Purpose: to show what hardware components ("nodes") exist, what software components ("artifacts") run on each node, and how the different pieces are connected.


![deployment diagram](https://github.com/AlaaZme/DSM-Democratic-Shop-Managment/blob/master/Docs/diagrams/deployment%20digram.png)

### Class Diagram
**Class Diagram Purpose:** a type of static structure diagram that describes the structure of a system by showing the system's classes, their attributes, operations (or methods), and the relationships among objects.


![](https://raw.githubusercontent.com/AlaaZme/DSM-Democratic-Shop-Managment/master/Docs/nomnoml%20(3).png)

### CRC Diagram
**CRC Diagram Purpose:** It focuses us, as designers, on the essentials of the class and prevents us from getting into its details and implementation at a time when such detail is probably counter-productive. It also discourages giving the class too many responsibilities.
![crc cards](https://github.com/AlaaZme/DSM-Democratic-Shop-Managment/blob/master/Docs/diagrams/crc%20cards.png)

### Sequence Daiagram
**Sequence Diagram Purpose:** an interaction diagram that shows how processes operate with one another and in what order.


![sequence daiagram](https://github.com/AlaaZme/DSM-Democratic-Shop-Managment/blob/master/Docs/diagrams/sequence%20diagram.png)

### State Daiagram
**State Diagram Purpose:** a type of diagram used to describe the behavior of systems.


![](https://github.com/AlaaZme/DSM-Democratic-Shop-Managment/blob/master/Docs/SDS/State%20Daiagram%20(2).png)

## presistance Daiagram
**The Renovations data will be saved in a Mongo database structured in following collections:**


![Presistance daiagram](https://github.com/AlaaZme/DSM-Democratic-Shop-Managment/blob/master/Docs/SDS/Presistance.png)



### Non-functional Requirements
- The system is a mobile cross platform system, as required.
- Only admin creates users
- REST API 
- Product usage language in Hebrew  
- Unique key Phone Number
- Login connection will not take more than 6 Seconds

### Initial Test Plan
-	Create Product Release.
-	Trivial functionality testing
-	Login
-	Create/Edit/Delete User 
-	Create new Product
-	Product comment
-	Send push notification 
-	View schedule
-	View Volunteers
-	Make sure all page redirection and links working
-	Fetch Facebook post
-	Product status changes
