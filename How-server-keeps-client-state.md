Server will keep a structure so to allow mapping between a user(id) and a client(socket).
            {user_id: socket, ...}

Also, server will keep several details about the state of each client. The server will organize connected clients in groups. What they do and their name follows:

## clients
    All connected clients.

## admin:collections
    All clients logged as root and viewing listing of all collections.

## collection:home:[id]
   All clients that are viewing a collection with id of [id].

## collection:images:[id]
   All clients that are viewing the images of the collection with id of [id].

## admin:users
   All clients logged as root and viewing listing of all users.

## collections:public
    All clients that are viewing the public collections listing.

## collections:mine
    All clients that are viewing own collections listing.


