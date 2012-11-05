All applications you deploy in your Cozy Cloud are web applications, so keep in mind you can build it your own way. You will find here the way we make our app at Cozy Cloud.

## Single page application

We only make single page-application. That means that the application page is never reloaded, all data required to be displayed are grabbed through AJAX requests. UI is updated with simple javascript commands. To deal with the DOM we use mainly JQuery.

## Front-end 

### MVCC (BackboneJS)

The front-end is fully written in Javascript and aims to be displayed in a browser.
Our front-end is based on the Model View Collection Controller pattern, it means you separate your view (html templates) from the logic (controller) and the data (model + collection). There is also object called routers to manage history and URL hash.

### Styles (Boostrap Twitter)

To style our application we use the Twitter Bootstrap framework. It gives tons of helpers to build quickly a decent UI.

### How we write it

We use Coffeescript to write ou Javascript code and Stylus to write our CSS code. Both require a compilation time. To make it not painful we use the Brunch Framework wich assemble build our code to JS and CSS and assemble it to one single file (one for each).

## Backend

### MVC (RailwayJS)

### Data System Adapter

### Initializers