### 1. Introduction & Capabilities
This document serves us as a documentation, and a guideline to the implementation of our project, and supply a snapshot of the intended system from multiple points of view. We've taken into account the customer requirments and designed the system according to it.

| # | Capability | Risk Level if not implemented |  Capability Description |
|:---------|:---------|:---------|:---------|
|1| Log in | Critical | To use our software, a user must log in so it would be able to extract the relevant information for the exact user from the database. |
|2| Create a new group | Critical | A user must be a member in a group in order to create a list. |
|3| Add new user to a group | Critical | The main goal of the project is to share the groceries lists between different people. If we won't be able to add users to a group then we miss our goal. |
|4| Create list | Critical | Creating a new groceries list. |
|5| Adding a product to a list | Critical | Adding a new product to a specific list. |
|6| Removing product from a list | Critical | Removing a product from a list. |
|7| Removing a user from a group | Medium | This capability is related only to a group admin, that can decide to remove a certain user from a group. |
|8| Changing products details in a list | Medium | Changing the quantity of a certain product within a list. |
|9| Change group admin | Low | In case we won't implement this capability then once created a group, there will be no way to change the admin. |
|10| Change name of a group/list | Low | Changing the name of a group or a list. |

### [2. Deployment Diagram] (https://github.com/snir-sh/Grosharies/wiki/Deployment-Diagrams)

### [3. CRC Cards](https://github.com/snir-sh/Grosharies/wiki/CRC) & [Class Diagrams](https://github.com/snir-sh/Grosharies/wiki/Class-Diagrams)

### [4. Sequence Diagrams] (https://github.com/snir-sh/Grosharies/wiki/Sequence-Diagrams)

### [5. Persistence] (https://github.com/snir-sh/Grosharies/wiki/Persistence)

### 6. Non Functional Requests
| # | Requirement | Description |
|:--------------|:------------------------------------|:-------|
|1| Accessibility | Easy and simple to use design for a better user experience. |
|2| Backup | Ensure our database safety in case of a data loss event. |
|3| Compatibility | Supporting as many browsers from different platforms. |
|4| Documentation | Reasonable documentation with functional specifications. |
|5| Extensibility | Adding features and customizations according to user's feedback. |
|6| Price | Free of charge, anyone can use it. |
|7| Privacy | Not allowing access to other user's list to respect their privacy. |

### 7. Risks Management
| # | Risk | Level of effect |  Probability | Avoidance steps | Alternative plan |
|:---------|:---------|:---------|:---------|:---------|:---------|
|1| Dissatisfaction of the costumer |  High | Low | Working in collaboration with the costumer according to what he needs from the software. |
|2| Low security level | Medium | Medium | Using high security development platforms (Java, .NET, MS SQL server) and using advanced encryption methods |
|3| Unstable WebService | Low | Low | Test our software and take good care of exceptions handling |
|4| Lack of time for completing development | High | High | Prioritize tasks by relevance and importance | Splitting the work within the group depending on their knowledge |
|5| Programming in python | High | High | Pre-learning python and help each other solving difficult problems | Splitting the tasks according to each one's knowledge |
|6| Bad design of the database | High | Medium | Discussing about the database by all of the group members along the development of the project | If there's time, changing our database to a better stucture to suit our needs |