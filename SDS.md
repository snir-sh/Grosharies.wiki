## Introduction
This document serves us as a documentation, and a guideline to the implementation of our project, and supply a snapshot of the intended system from multiple points of view. We've taken into account the customer requirments and designed the system according to it.

## Capabilities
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