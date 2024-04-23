# Security FAQ 
## What is a difference between roles and permissions?
In our understanding a *permission* is a user's property that allows certain action(s) to be taken. For example `ADD_PRODUCT` is a permissions which allows user to add new products. 

A *role* on the other hand is a set of permissions, for example if user has a role `MODERATOR` which contains `ADD_PRODUCT` and `REMOVE_OPINION`, it means that they can perform actions within the scope of these permissions in our case -- add new products and remove opinions. 

🤓 It is important to note that these definitions are valid only within our application and our code -- spring security has different definition of a permission. 🤓

## How to secure an endpoint?
TODO
1. swagger 
2. @PreAuthorize

## What is a difference between `hasRole` and `hasAuthority`? Which should be used?
TODO