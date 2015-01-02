Server will reply to requests using the 'client.response' api. The following section will list the functions by type. Also, it will list expected 'params', possible replies and error types. Every function will emit the error 'generic' when an error that is not listed occurs. Server expects:
* type: string
* id: int
* params: object


## user.signup [OK]
    Create new account

### params
* displayName: text
* email: email
* username: text
* password: text

### reply
* user: USER

### error types
* username - username already in use
* email - email already in use


## user.edit [OK]
    Edit the settings of an account

### permission
    Logged as root user OR logged as user being edited

### params
* userId: text
* displayName: text (Optional)
* email: email (Optional)
* password: text (Optional)

### reply
* user: USER


## user.remove [OK]
    Log user out. Remove user account. Data related to user will be removed.

### permission
    Logged as user being removed or root user.

### params
* userId: text


## user.removeAll [OK]
    Remove all users that are not root users


## user.login [OK]

### params
* username: text
* password: text

### reply
* user: USER - logged user

### error types
* credentials


## user.isLogged [OK]
    Checks if user is logged into the system.

### reply
* logged: BOOLEAN - if user is logged into system or not


## user.logout [OK]
    Logs user out.


## user.list [OK]
    Requests list of all users. Restricted to root users. 

### reply
* users: [USER]


## collection.create [OK]
    Create new collection, owned by logged user.

### params
* title: text
* description: text
* privacy: text - [‘private’, ‘public’]
* cover_file_url: text

### reply 
* collection: COLLECTION


## collection.edit [OK]
    Edits a collection

### params
* collectionId: text
* title: text(Optional)
* description: text(Optional)
* privacy: text(Optional)
* cover_file_url: text(Optional)

### reply
* collection: COLLECTION


## collection.remove [OK]
    Removes a collection

### params
* collectionId: text


## collection [OK]
    Requests details of one collection

### params
* collectionId

### reply
* collection: COLLECTION

### error types
* private


## collection.list [OK]
    Lists all collection of the application. Must be root user

### params
* limit: number
* offset: number
* orderBy: text - [‘recent’, ‘score’, ‘title’, null]
* reverseOrder: boolean

### reply
* collections: [COLLECTION]


## collection.list.public [OK]

### params
* limit: number
* offset: number
* orderBy: text - [ ‘recent’, ‘score’, ‘title’, null]
* reverseOrder: boolean

### reply
* collections: [COLLECTION]


## collection.list.mine [OK]

### params
* limit: number
* offset: number
* orderBy: text - [‘recent’, ‘score’, ‘title’, null]
* reverseOrder: boolean

### reply
* collections: [COLLECTION]


## image [OK]
    Requests details of one image

### params
* imageId: text

### reply
* image: IMAGE

### error types
* private


## image.create [OK]

### params
* collectionId:text
* title: text
* fileUrl: text

### reply
* image: IMAGE


## image.edit [OK]

###params
* collectionId: text
* title: text (Optional)
* fileUrl: text (Optional)

### reply:
* image: IMAGE


## Image.remove [OK]

### params
* imageId: text


## image.score [OK]

### params
* imageId: id
* score: int

### reply
* image: IMAGE


## image.list.collection [OK]

### params
* collectionId: text
* limit: number
* offset: number
* orderBy: text - [‘recent’, ‘score’, ‘title’, null]
* reverseOrder: boolean

### reply
* collections: [COLLECTION]
