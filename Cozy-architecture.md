# Diagram

![Cozy Cloud Architecture Diagram](https://www.cozycloud.cc/media/images/wiki/archi_cozy_cloud_full.png)

# Principles

## App Management

### Cozy Controller

Cozy Controller (based on [Haibu](https://github.com/nodejitsu/haibu)) is the tool used by your Cozy Cloud to install, start and stop applications. It runs the Cozy Cloud stack : Proxy, Home and Data System and start/stop/install/uninstall user applications.

### [[Proxy|https://github.com/mycozycloud/cozy-proxy/wiki]]

It's the gate for user requests to access to the Cozy Platform. It handles authentication and redirects incoming requests to the right application. It can be reset dynamically via an HTTP request. When reset, it takes application data from Cozy Home app and rebuild all its routes from them.

Example: 

    http://proxyurl/apps/notes/ is redirected to http://localhost:9202/.

There are public routes too (they don't require authentication):

    http://proxyurl/public/notes/ is redirected to http://localhost:9202/public.

### Home

It is the app used to manage other applications (install/uninstall/update). There is a REST API and a User interface for that. Users connect to this app to manage their Cozy Cloud.

### [[Data System|https://github.com/mycozycloud/cozy-data-system/wiki]]

It is the layer between all the data (DB, filesystem and indexes) and the applications. It makes persistence easier for applications. 

### [[Apps|https://github.com/mycozycloud/cozy-setup/wiki/Existing-apps]]

All application are spawned by Haibu. They don't require to deal with authentication and used Data System to access to the Cozy Cloud data.

## Data

### Files and Data : [[CouchDB|http://couchdb.apache.org/]]

All data are stored as JSON documents inside a CouchDB instance. CouchDB handles file attachment too.

### [[Data Indexer|https://github.com/mycozycloud/cozy-data-indexer]]

We built our own data indexer on top of whoosh, a Python library to manage indexation. Our data indexer is a simple REST API written with Tornado. The Data System communicates directly with it to manage data indexation.

## Tools 

### [[Redis|http://redis.io/]], pub/sub

Redis is a key-value store that is useful to handle caching and communication between applications. It also stores the current user session. The data system publishes data changes through Redis. Any applications can subscribe to the right channel (one channel for docType) to be kept informed of the data modifications.

### SMTP Server

SMTP server allows Cozy applications to send emails.