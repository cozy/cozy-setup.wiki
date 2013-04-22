## Schema

![Cozy Cloud Architecture Diagram](https://www.cozycloud.cc/media/images/wiki/archi_cozy_app.png)

## Principle

All applications you deploy in your Cozy Cloud are web applications, so keep in mind you can build it your own way. What you will find here is simply the way we make our app at Cozy Cloud. 

For now, all apps for Cozy Cloud must be written on top of NodeJS.

### Single page application

At Cozy, we only make single page-application. That means that the application page is never reloaded, all data required to be displayed are grabbed through AJAX requests. UI is updated with simple javascript commands. To deal with the DOM we use mainly [JQuery](http://jquery.com/).

The backend provides only a data API which give access to resources through HTTP requests. All data are exchanged following the JSON format.

## Front-end 

### MVCC ([Backbone](http://backbonejs.org/))

The front-end is fully written with Javascript and aims to be displayed in a browser.
Our front-end is based on the Model View Collection Controller pattern, it means you separate your view (html templates) from the logic (controller) and the data (model + collection). There is also objects called routers to manage history and URL hash.

### Styles ([Bootstrap Twitter](http://twitter.github.com/bootstrap/))

To style our application we use the Twitter Bootstrap framework. It gives tons of helpers to build quickly a decent UI.

### How we write it

We use [Coffeescript](http://coffeescript.org/) to write ou Javascript code and [Stylus](http://learnboost.github.com/stylus/docs/functions.html) to write our CSS code. Both require a compilation time. To make it not painful we use the [Brunch](http://brunch.io/) Framework wich builds our code to JS and CSS and assembles it in a single file (one for each).

## Backend

### MVC ([[CompoundJS |http://compoundjs.com/]])

The backend is built on a classical MVC Framework. Views are simple HTML templates, controllers handles incoming requests and Model manage relation with database and data processing.

NB: We don't use views because we are in a single page app. Only a single entry point is required to furnish html base page and JS scripts.

### Initializers

CompoundJS upports the concept of initializers. Initializers are small piece of code that should be run before the server starts. For exemple it is useful to register requests to data-system.

### Data System Adapter

#### ODM

CompoundJS uses [[JugglingDB|https://github.com/1602/jugglingdb]] as ODM. See project page for details. Juggling is a generic ODM that requires an adapter for the database you want to use. So we provide a specific adapter to work with the Cozy Cloud Data System. 

#### Adapter

The Cozy Cloud [[JugglingDB|https://github.com/1602/jugglingdb]] adapter is pretty simple to use. See [[Project README|https://github.com/mycozycloud/jugglingdb-cozy-adapter/blob/master/README.md]] for details.

#### Database requests

Because persistence is based on CouchDB, requests must be written in advance. Requests are map/reduce functions that needed to be registered to be executed. More informations in the [[Data System|https://github.com/mycozycloud/cozy-data-system/wiki]] documentation.
