### 1. Introduction & Capabilities
This document serves us as a documentation, and a guideline to the implementation of our project, and supply a snapshot of the intended system from multiple points of view. We've taken into account the customer requirments and designed the system according to it.

| Capability | Risk Level if not implemented |  Capability Description |
|:---------|:---------|:---------|
| Log in | Critical | To use our software, a user must log in so it would be able to extract the relevant information for the exact user from the database. |
| Create a new group | Critical | A user must be a member in a group in order to create a list. |
| Add new user to a group | Critical | The main goal of the project is to share the groceries lists between different people. If we won't be able to add users to a group then we miss our goal. |
| Create list | Critical | Creating a new groceries list. |
| Adding a product to a list | Critical | Adding a new product to a specific list. |
| Removing product from a list | Critical | Removing a product from a list. |
| Removing a user from a group | Medium | This capability is related only to a group admin, that can decide to remove a certain user from a group. |
| Changing products details in a list | Medium | Changing the quantity of a certain product within a list. |
| Change group admin | Low | In case we won't implement this capability then once created a group, there will be no way to change the admin. |
| Change name of a group/list | Low | Changing the name of a group or a list. |

### [2. Deployment Diagram] (https://github.com/snir-sh/Grosharies/wiki/Deployment-Diagrams)
The deployment diagram describe the hardware devices and software that our program is based upon.
### [3. CRC Cards](https://github.com/snir-sh/Grosharies/wiki/CRC) & [Class Diagrams](https://github.com/snir-sh/Grosharies/wiki/Class-Diagrams)
The class diagram is an initial sketch of our program inner classes including variables and methods. This will also be an indication of our development progress.
### [4. Sequence Diagrams] (https://github.com/snir-sh/Grosharies/wiki/Sequence-Diagrams)
The sequence diagram simulates the software's behavior between the different layers.
### [5. Persistence] (https://github.com/snir-sh/Grosharies/wiki/Persistence)
All the data about our users, groups and lists will be saved to Google Datastore.
### 6. Non Functional Requests
| Requirement | Description |
|:------------------------------------|:-------|
| Accessibility | Easy and simple to use design for a better user experience. |
| Backup | Ensure our database safety in case of a data loss event. |
| Compatibility | Supporting as many browsers from different platforms. |
| Documentation | Reasonable documentation with functional specifications. |
| Extensibility | Adding features and customizations according to user's feedback. |
| Price | Free of charge, anyone can use it. |
| Privacy | Not allowing access to other user's list to respect their privacy. |

### 7. Risks Management
| Risk | Level of effect |  Probability | Avoidance steps | Alternative plan |
|:---------|:---------|:---------|:---------|:---------|
| Dissatisfaction of the costumer |  High | Low | Working in collaboration with the costumer according to what he needs from the software. |
| Low security level | Medium | Medium | Using high security development platforms (Java, .NET, MS SQL server) and using advanced encryption methods |
| Unstable Web Service | Low | Low | Test our software and take good care of exceptions handling |
| Lack of time for completing development | High | High | Prioritize tasks by relevance and importance | Splitting the work within the group depending on their knowledge |
| Programming in python | High | High | Pre-learning python and help each other solving difficult problems | Splitting the tasks according to each one's knowledge |
| Bad design of the database | High | Medium | Discussing about the database by all of the group members along the development of the project | If there's time, changing our database to a better structure to suit our needs |

### 8. Product Documentation
####Log In
In order to log in to our system a person can choose between two ways:

1. Register and create a new account in our website. For doing that a user must fulfill a username and a password.

2. Log in using you're Google account via Google API or by using you're Facebook account via Facebook API.


####Manage Groups
After the log in process, the user will have access to manage his own groups, by all the operations bellow:

1. Add and remove groups.

2. Add and remove users to existing group.*

*Only if the user has the permission to do so.

####Manage Lists
After choosing a group, the user will be able to view the lists related to the selected group. The user will be provided with the following operations:

1. Add and remove lists.*

2. Exit from selected list.

*Only if the user has the permission to do so.

####Manage Products
After choosing a list, the user will be able to view the products that are in the list. The user will be provided with the following operations:

1. Add and remove products.*

2. Add and remove users from the list.*

*Only if the user has the permission to do so.

####FAQ
**Q.** How can I log in? <br/>
**A.** You can choose to log in with your Google/Facebook account, or by supplying a Username and Password if already registered.

**Q.** Can I add new people to a group after I already created it? <br/>
**A.** Of course! you can add as many people as you want even after creating the group.

**Q.** If I'm a member in a group and I created a new list, can I decide who can use the list?  <br/>
**A.** Yes, if you created the list, you become the list admin. The list admin can decide who is viewer and who is partner on your list. 

**Q.** If I'm a member in a group which has another person as a manager, can I still add new people to it? <br/>
**A.** Yes. But they won't be added until the group's admin confirm it.

**Q.** Is it possible to access your system via mobile phones? <br/>
**A.** Yes, but at the moment we don't have a mobile application, so you can access it through your browsers like Chrome/Firefox/Safari.

**Q.** Can i leave a group even if i'm the manager? <br/>
**A.** Yes, it is possible, but if you want to keep the group you will have to choose a new manager instead. Otherwise the group will be deleted permanently.
