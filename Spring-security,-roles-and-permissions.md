# Security FAQ 
## What is a difference between roles and permissions?
In our understanding, a *permission* is a user property that allows the user to take certain action(s). For example, ADD_PRODUCT is a permission that allows the user to add new products.

A *role* on the other hand is a set of permissions, for example if user has a role `MODERATOR` which contains `ADD_PRODUCT` and `REMOVE_OPINION`, it means that they can perform actions within the scope of these permissions in our case -- add new products and remove opinions. 

In our system we assign permissions to user by assigning a role(s). We call it *role granting*. There is no mechanism that supports adding a permission directly to the given user.

User may have more than one role assigned, e.g. moderator has `USER` and `MODERATOR` roles, it means that the resultant permissions set is defined by the union of permissions in scope of these roles.

🤓 It is important to note that these definitions are valid only within our application and our code. Spring security has different definition of a permission. 🤓

## How to secure an endpoint?
TODO
1. swagger 
2. @PreAuthorize

## What is a difference between `hasRole` and `hasAuthority`? Which should be used?
TODO


## How to add new roles an permissions?