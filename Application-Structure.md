## Below is a relatively high level overview of the application(s) structure
#### Bolded files/dirs are important to building out more functionality.
|Files|Description|
|---------------------|-----------|
|bin/www              |Holds the file which is executed to run the Node.js server                      |
|certs/               |HTTPS certificates/keys for demo purposes                                       |
|e2e/                 |Directory for end-2-end tests                                                   |
|**routes/**          |This is the directory which holds the routes for the Node.js server side logic. |
|**routes/server.js** |This file contains the actual server API route definitions and logic.           |
|**src/**             |Holds the Angular4 application. There are a lot of dirs in here. See [this](https://angular.io/guide/quickstart).  |
|**src/app/**         |Holds the actual Angular app logic and component definitions.                   |
|... build files      | |
|README.md            | |
|app.js               |The main node.js server application, mostly standard node stuff here.           |
|... build files      | |
|package.json         |Holds info on the project dependencies for npm                                  |
|... build files      | |

As with many modern web applications this project is essentially two separate applications which communicate via an API. The Node.js application lives on a server somewhere and serves the client-side application when a client visits the `/` route of the server. 
* routes/, bin/, and app.js all belong to the Node.js server application.
* src/ holds all the logic for the Angular client-side application.
* Everything else is pretty much only config files or build files for the client-application.