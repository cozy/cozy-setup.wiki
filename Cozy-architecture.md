# Diagram

![Cozy Cloud Architecture Diagram](https://www.cozycloud.cc/media/images/wiki/archi_cozy_cloud_full.png)

# Principles

## App Management

### [[Cozy Controller|https://github.com/mycozycloud/cozy-controller]]

Cozy Controller (based on [Haibu](https://github.com/nodejitsu/haibu)) is the tool used by your Cozy Cloud to install, start and stop applications. It runs the Cozy Cloud stack : Proxy, Home and Data System and start/stop/install/uninstall user applications.

### [[Proxy|https://github.com/mycozycloud/cozy-proxy/wiki]]

It's the gate for user requests to access to the Cozy Platform. It handles authentication and redirects incoming requests to the right application. It can be reset dynamically via an HTTP request. When reset, it takes application data from Cozy Home app and rebuild all its routes from them.

Example: 

    http://proxyurl/apps/notes/ is redirected to http://localhost:9202/.

There are public routes too (they don't require authentication):

    http://proxyurl/public/notes/ is redirected to http://localhost:9202/public.

### [[Home|https://github.com/mycozycloud/cozy-home]]

It is the app used to manage other applications (install/uninstall/update). There is a REST API and a User interface for that. Users connect to this app to manage their Cozy Cloud.

### [[Apps|https://github.com/mycozycloud/cozy-setup/wiki/Existing-apps]]

All application are spawned by the Cozy-Controller. They don't require to deal with authentication and used Data System to access to the data.

## Data

### [[Data System|https://github.com/mycozycloud/cozy-data-system/wiki]]

It is the layer between all the data (DB, filesystem and indexes) and the applications. It makes persistence easier for applications. It checks that applications that request certain doctypes are allowed by the user to do so and it publishes data changes to all applications. We provide a driver for the JugglingDB ORM so using the Data System is dead simple.

You will only access the persisted data through the Data System, not directly from CouchDB.

### Files and Data : [[CouchDB|http://couchdb.apache.org/]]

All data are stored as JSON documents inside a CouchDB instance. CouchDB handles file attachment too.

### [[Data Indexer|https://github.com/mycozycloud/cozy-data-indexer]]

We built our own data indexer on top of whoosh, a Python library to manage indexation. Our data indexer is a simple REST API written with Tornado. The Data System communicates directly with it to manage data indexation.

### SMTP Server

SMTP server allows Cozy applications to send emails.