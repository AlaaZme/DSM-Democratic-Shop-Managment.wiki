# SDS - Software Design Specification
![](https://raw.githubusercontent.com/AlaaZme/DSM-Democratic-Shop-Managment/master/Docs/imageedit_14_6936051189.gif)

## Document Goals
This document will outline in detail the software architecture and design and be guideline to the implementation of our product, for the Project 'DSM - Beshutaf' is a cross platfrom mobile application. This document will provide several views of the system's design in order to facilitate communication and understanding of the system. It intends to capture and convey the significant architectural and design decisions that have been made for this project.

## Product capabilities
**• DB that includes workers & products info**:-       
**• connect to discourse platform** :-      
**• View  Work schedule** :-           
• **login and registration system** :-          
• **edit/ delete Volunteer**      
• **login and registration system** :-         
**• Suggest new Product** :-          
Every Volunteer can suggest a new product for the supermarket           
**• View all suggested products** :-            
All the Volunteers can see a list of suggested products                    
**• Push notification message** :-         
Admin can send a push notification to all the Volunteers                     
**• connect to discourse platform** :-      
All Volunteers can visit the forum via link      
• **edit/ delete Volunteer**                
Admin can edit Volunteers personal information      


# UML Modeling   
## Deployment Diagram
this diagram shows the main components used in the product Deployment process     
![](https://raw.githubusercontent.com/AlaaZme/DSM-Democratic-Shop-Managment/master/Docs/Web%20Deployment.png)
## Class Diagram   
This Diagram illustrates the movement between the pages in Addition to the Class Diagram itself.  
![](https://raw.githubusercontent.com/AlaaZme/DSM-Democratic-Shop-Managment/master/Docs/nomnoml%20(3).png)

## Sequance Diagram
The following diagram illustrates the adding of a new Product through the DB to Admins authentication and Displaying        
![](https://raw.githubusercontent.com/AlaaZme/DSM-Democratic-Shop-Managment/master/Docs/sequanceD.png)

## Persistence and Web Deployment
![](https://raw.githubusercontent.com/AlaaZme/DSM-Democratic-Shop-Managment/master/Docs/db%20(1).png)

## Non-Functional Requirements     
    
•	The system is a mobile cross platform system, as required.       
•	Only admin creates users              
•	The product final design by client’s  requirement (the client will take care of it)        
•	REST API (access outside sources)              
•	Product usage language in Hebrew            
•	Unique key Phone Number        
•	Login connection will noy take more than 6 Seconds              
 replace links
2.	As less link changes as possible

# Related Documentation
- [Risk Management](./inception#risk-management)
- [[user manual]]
- [[SDS Review Summary]]
