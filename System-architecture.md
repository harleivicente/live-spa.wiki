# System architecture

Back-end will provide public folder from which client can load application: html, js, css, image and other files.
Front-end applications can access the following websocket api's: **server.request**, **server.control**. The server can communicate with client via **client.response**, **client.control** and **client.broadcast** websocket api's. Back-end keeps the state for each client so it is aware of how, what and when the client is performing actions.

