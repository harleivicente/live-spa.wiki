Server must know what socket every logged user is using. And for a given socket, the server must keep data that will be available for as long as the socket connection is up.

The server will organize connected clients in groups. What they do and their name follows:

## clients
    All connected clients.

## admin
    All clients that have with root user logged.

## collection:[id]
   All clients that are viewing a collection home/images with id of [id].

## collections:public
    All clients that are viewing the public collections listing.

## collections:mine
    All clients that are viewing own collections listing.


