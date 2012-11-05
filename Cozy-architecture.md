# Diagram

![Cozy Cloud Architecture Diagram](https://www.cozycloud.cc/media/images/wiki/archi_cozy_cloud_full.png)

# Principles

## App Management

### Haibu

[Haibu](https://github.com/nodejitsu/haibu) is the tool used by your Cozy Cloud to install, start and stop applications. It can run applications you build and is used to run the Cozy Cloud stack : Proxy, Home and Data System.

### Proxy 

It's the gate to access to the Cozy Platform, it handles authentication and redirects incoming requests to the right application. It can be reset dynamically via an HTTP request. When reset, it takes application data from home app and rebuild all its routes from them.

Example: 

    http://proxyurl/apps/notes/ is redirected to http://localhost:9202/.

### Home

It is the app used to manage other applications (install/uninstall). There is a REST API and a User interface for that. Users connect to this app to manage their Cozy Cloud.

### Data System

It is the layer between all the data (DB, filesystem and indexes) and the applications. It makes persistence easier for applications. 

## Data

### Data System

### Files and Data : CouchDB

### Whoosh

## Tools 

### Redis

### SMTP Server