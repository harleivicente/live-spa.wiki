Client expect the following format:

* type: string
* data: object

**Defining some actions**
* Edit - An entity had at least one attribute changed by user. Entity had zero or more attribute defined by server action.
* Update - Entity had one or more attributes changed by server. Entity had no attributes changed by user.

**Broadcast types**

## collection
    A collection is created/edited/removed/updated.

### Conditions for broadcast
* location “admin”
* location “collections:public”
* location: “collection:[id]”
* User is owner & location: “collections:mine”

### Data 
* collection_id: string
* author_id: string
* action: text - [edit, add, remove, update]
  

## image
    Image is created/edited/removed/updated.

### Conditions for broadcast
* location: “collection:[id]”

### Data
* image_id: string
* author_id: string
* action: text - [edit, add, remove, update]


## user 
    User has been created/edited/removed

### Conditions for broadcast
* location: “admin”
* Logged as the very user

### Data
* user_id: string
* author_id: string
* action: text - [edit, add, remove]


## user.logout
    User logged out.

### Condition for broadcast
* Logged as user

### Data
* user_id: text
