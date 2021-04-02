`modchat-server` uses the following technologies: 

* Node.js
* NPM
* Express 4.x
* Socket.io

The goal of the project is to create a brand-new modular server for Modchat, which is a moderated chat platform designed for [Scratchers](https://scratch.mit.edu/).  You can find the original monorepo at [micahlt/modchat](https://github.com/micahlt/modchat).  `modchat-server` should be able to duplicate all functionality of the server aspects of `micahlt/modchat`.  There should be two different segments of `modchat-server`.  The first is the Socket.io section that handles message sending and anything else realtime.  The second is the Express section that should handle more static data (such as room data and online user lists.  