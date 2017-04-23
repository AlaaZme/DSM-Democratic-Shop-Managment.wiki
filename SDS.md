# SDS - Software Design Specification
- [[Introduction Document Goals]]
- [[Main Product Features & Capabilities]]
- [[Related Documentation]]
- [[UML Modeling]]   
    * [[Deployment Diagram]]
    * [[CRC Cards & Class Diagrams]]  
    * [[Sequence & State Diagrams]]
- [[Persistence]]
- [[Non-functional Requirements]]
- [[Initial Test Plan]]

This document will outline in detail the software architecture and design for the Project 'DSM' (Democratic Shop Managment) Native application. This document will provide several views of the system's design in order to facilitate communication and understanding of the system. It # Introduction Document Goals
intends to capture and convey the significant architectural and design decisions that have been made for this project
### Document Goals:
- 	To describe the software structure.
- 	To describe the software components
- 	To describe the relations between each component in our product.
- 	To set a proper infrastructure for the future development.
- 	To enlighten the flow of our software.
- 	To set an anchor for the correctness of our functional implementation.
- 	To serve as a basis for the future software testing

# Main Product Features & Capabilities
## Main Product Features :
#### 1.	Sign in to the dashboard as an admin
The volunteers coordinator will be able to sign in to the service dashboard with supreme permissions. The admin dashboard view will supply a dedicated features that includes:
-    Add, Edit or delete a volunteer to/from the DB and specify it's specializations.
-    Accept or decline a product that has been promoted by a volunteer to be in the store shelves.
-    Send push notifications to all volunteers.
-    Add a pinned post to be displayed to all.

#### 2.	Add a suggest for a product to be sold in the store.
-   Each volunteer can suggest a product to be sold in the store but for it to be sold it has to go throw a vote with all users, meaning how many users think the product is good and should be sold in the store and how many don't.

#### 3.	Sign in to the dashboard as a volunteer.
-   View the pinned posts by admins.
-   View products that been promoted and vote on them.



***
| | Capability | Capability Description | Risk Level |
| ------------- | ------------- | ------------- | ------------- |
| 1  | Add new volunteer  | the system's admin will have the capability to add new volunteers with certain authorizations  | critical |
| 2  | Manage products  | Adding or removing a product from the store.  | high  |
| 3  | Persistent Database   | One of the primary requirements of the client is the ability to store & manipulate data  | medium  |
| 4  | Sign-up and Log-In system   | The app is intended for the use of only the organization's volunteers, thus requires user verification  | high  |

# Related Documentation
- [Risk Management](./inception#risk-management)
- [[user manual]]
- [[SDS Review Summary]]

## UML Modeling
### deploymaent diagram

adiing img










Write a small message here explaining this change. (Optional)
Save Page
Contact GitHub API Training Shop Blog About
© 2017 GitHub, Inc. Terms Privacy Security Status Help