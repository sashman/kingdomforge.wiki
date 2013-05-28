## Game

### Inspirations

* Graphically inspired by Legend of [Zelda: Link to the Past](http://en.wikipedia.org/wiki/The_Legend_of_Zelda:_A_Link_to_the_Past)
* Open procedural generated world, a like Minecraft and Terraria
* 


## Software architecture
### What we have so far 

* [Web client](https://github.com/sashman/kingdomforge/tree/crafty): See files in src directory
* [Nodejs web server](https://github.com/sashman/kingdomforge/tree/crafty): See app.js file
* [Stand alone terrain_generator module] (https://github.com/sashman/terrain_generator)

### Goal

The aim is to have 2 distinct use applications:

* Web base game client
* Game server

And at least one managed service:

* Database of users
* Web front end allowing to create accounts

#### User applications

The game web client should be available for the clients to access at all time. The initial phase of the server is to only have one instance running on our own physical machine, later the server should be available for download.

#### Web client

Most of the underlying architecture for the game client is already in place. However it might still change to accommodate the server development.

##### Server

The initial design of the back end should be as follows:

* [Authoritative approach] (http://www.gabrielgambetta.com/?p=22).
* The server should consist of the web-facing nodejs server.
* The nodejs server should govern only high level tasks such as passing data to the client.
* The meat of calculations should be done by modules written in C++ and using nodejs native extensions.
* A lot of the code has to be shared between the server and the client to accommodate for server side calculations. But how can this be done elegantly with a lot of calculation code being in C++?
* The server has to store the current state of the the game world and all of the entities ([for now] (https://github.com/sashman/kingdomforge/wiki/Roadmap#foregrounding-and-backgrounding-architecture)).
* The server should also accommodate for a database for keeping state when it has been shut down.
* The server should have a unified logging system, most likely stored in a database as opposed to a raw file.

Useful links for research:
* [Networking using javascript] (http://buildnewgames.com/real-time-multiplayer/) - _This includes a good example of an authoritative server._
* [Communication between nodejs <-> C++] (http://www.slideshare.net/nsm.nikhil/writing-native-bindings-to-nodejs-in-c) [More examples] (https://www.cloudkick.com/blog/2010/aug/23/writing-nodejs-native-extensions/) - _Note: the alternative would be to have the two processes communicating via TCP sockets_


#### User database

This will be a database for users to authenticate against. Good candidate would be a ruby on rails instance.
