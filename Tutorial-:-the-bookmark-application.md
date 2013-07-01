## Getting started

Follow the [[Getting Started Guide|Getting Started]], then update README file of your application.

This tutorial requires you know Coffee-script and JQuery.

After each operation you should commit your code. For your information, to deploy your application in your cozy cloud a git repository is mandatory. 

    git commit -a -m "change home page title and entry point template"
    git push origin master

Then if you want to see the result in production, deploy it:

    cozy deploy

or if you didn't set your deploy configuration:

    cozy install myapp https://github.com/mycozycloud/cozy-tutorial.git --url https://33.33.33.10/

## Display Bookmark list

### Frontend

#### Templates

To start we are going to modify our entry page. Let's put our title and prepare our list. For that modify the file *client/app/views/templates/home.jade* ([[Jade|http://jade-lang.com/]] is a simple templating language inspired by [[HAML|http://haml.info/]]). .

```jade
  #content
     h1 My bookmarks
     div#bookmark-list
```

and change title in *client/app/assets/index.html*. Why is there an html file ? That's our entry point. We need a classical HTML page to load our application script, then only Jade templates are required.

```html
  <title>My Bookmarks</title>
```

#### Views

Let's write our main view (explainations as comments), *client/app/views/bookmarks_view.coffee*:

```coffeescript
# This is where we import required modules
BaseView = require '../lib/base_view'
BookmarkView  = require './bookmark_view'
BookmarkCollection = require '../collections/bookmark_collection'

module.exports = class BookmarksView extends BaseView

    # This is the template we wrote above
    template: require('./templates/home')

    # Use a CSS selector to connect your view to a DOM element already rendered.
    el: 'body.application'

    # Called after the constructor
    initialize: ->

        # When you overrides a method from the superclass, you should consider
        # calling "super()"
        super()

        # To handle the sub views.
        @views = {}

        # We add listeners to the collection to be notified
        # when a element is added, removed or the collection reset
        @listenTo @collection, 'add', @addItem
        @listenTo @collection, 'remove', @removeItem
        @listenTo @collection, 'reset', @onReset

    # After DOM elements have been created
    afterRender: ->

        # Add random data to check that our view-model binding works fine.
        @collection.add [
            {title: "Cozy Cloud", url: "https://cozycloud.fr"}
            {title: "Cozy Blog", url: "http://blog.cozycloud.fr"}
        ]

    # Handler for event "add" from the collection
    addItem: (model) ->
        view = new BookmarkView
                        model: model
        @views[model.cid] = view.render()
        @$('#bookmark-list').append view.$el

    # Handler for event "remove" from the collection
    removeItem: (model) ->
        @views[model.cid].remove()
        delete @views[model.cid]

    # Handler for event "reset" from the collection
    onReset: (newCollection) ->
        view.remove() for id, view of @views
        newcollection.forEach @addItem
```
Don't be afraid of the apparent complexity, managing sub views is not hard but writing we'll see how to improve that at the end of the tutorial.
Now we have a view to link with our collection (that we have not coded yet). Each line of our list 
will be represented by a bookmark model that will be displayed in its own view. Basically, these are the sub views of our main BookmarksView view. Let's write it. 
 *client/app/views/bookmark_view.coffee*

```coffeescript
BaseView = require '../lib/base_view'

module.exports = class BookmarkView extends BaseView

    # This time the html component does not exist in the dom.
    # So, we don't refer to a DOM element, we just give
    # class and tag names to let backbone build the component.
    className: 'bookmark'
    tagName: 'div'

    # The template render the bookmark with data given by the model
    template: require './templates/bookmark'
```

That last view requires another template, *client/app/views/templates/bookmark.jade* :

```jade
.title #{model.title}
.url #{model.url}
```

#### Models

As you see the views are linked to a model and a collection. A collection is simply an array of models with extra functions.

Let's write the bookmark model,  *client/app/models/bookmark_model.coffee*:

```coffeescript
module.exports = class Bookmark extends Backbone.Model

    # This field is required to know from where data should be loaded.
    # We'll cover it better in the backend part.
    rootUrl: 'bookmarks'
```
Now we can finish writing the collection part, *client/app/collections/bookmark_collection.coffee*

```coffeescript
Bookmark = require '../models/bookmark_model'

module.exports = class BookmarkCollection extends Backbone.Collection

    # Model that will be contained inside the collection.
    model: Bookmark

    # This is where ajax requests the backend.
    url: 'bookmarks'
```

This is not over yet, we need to create and render the main view. The router is where you want to do that. We'll tell you more about Backbone routing in another tutorial, so for now just trust us and rewrite *client/app/router.coffee*:

```coffeescript
BookmarksView = require 'views/bookmarks_view'
BookmarkCollection = require 'collections/bookmark_collection'

# We'll cover the router in another tutorial.
module.exports = class Router extends Backbone.Router

    routes:
        '': 'main'

    main: ->
        # We create the collection here but do it where it fits the better for
        # your case.
        mainView = new BookmarksView
                            collection: new BookmarkCollection()
        mainView.render()
```

#### Style

Let's finish by adding some styles. Add following line to *client/app/views/styles/application.styl*:

```css
#content
    padding: 2em

#bookmark-list
    padding: 2em
    
    .bookmark
        margin: 1em 0

        .title
            font-weight: bold
```

### Backend

Front-end requires  an URL from where it could grabs the bookmark list. So let's write a resource that does this. We will locate it at "bookmarks/" path.

First create a route like this, in *config/routes.coffee*:

```coffeescript
exports.routes = (map) ->
    # This line is based on a convention that says 
    # that all GET requests sent to "/bookmarks/ should be routed
    # to the action "all" written in the file 
    # "app/controllers/bookmarks_controller.coffee"
    map.get 'bookmarks', 'bookmarks#all'
```

Then write corresponding action in *app/controllers/bookmarks_controller.coffee*: 

```coffeescript
action 'all', ->
    # A good practice is to put all data retrieving logic behind a simple API
    # which is called the model.
    # Here we use the method all to retrieve all bookmarks stored.
    Bookmark.all (err, bookmarks) ->
        if err
            send error: true, msg: "Server error occured while retrieving data.", 500
        else
            send bookmarks, 200
```

Now we know that we need an "all" method in our model, *app/models/bookmark.coffee*:

```coffeescript
module.exports = (compound, Bookmark) ->
    Bookmark.all = (params, callback) ->
        # Here we use the Data System API, We retrieve our data through a request
        # defined at application initialization.
        Bookmark.request "all", params, callback
```
Here is how we define the request, *config/initializers/requests.coffee" :

```coffeescript
module.exports = (compound) ->

    Bookmark = compound.models.Bookmark

    all = (doc) ->
        # That means retrieve all docs and order them by title.
        emit doc.title, doc

    Bookmark.defineRequest "all", all, (err) ->
        if err
            compound.logger.write "Bookmark.All requests, cannot be created"
            compound.logger.write err
           
# By the way we create a fake bookmark to test that our data are well sent.
    Bookmark.create
        title: "Cozy Cloud", url: "https://cozycloud.cc/"
```

And don't forget to describe the fields of our model, *db/schema.coffee*:

```coffeescript
Bookmark = define 'Bookmark', ->
    property 'title', String
    property 'url', String
```
### Link front-end and backend

To finish the first part of this tutorial we need to display data served by backend in our User Interface. For that we just have to modify *client/app/views/bookmarks_view.coffee*:

```coffeescript
    # After DOM elements have been created
    afterRender: ->

        # Show indiactor
        $('#bookmark-list').html '<em>loading...</em>'

        # Now we retrieve the data from the backend
        @collection.fetch
            success: ->
                $('#bookmark-list').find('em').remove()
            error: ->
                msg = "Bookmarks couldn't be retrieved due to a server error."
                $('#bookmark-list').find('em').html msg
```

## Create a bookmark

### Front-end

Let's add two fields and a button to allow user to enter a title and url for this new bookmark.
Modify *client/app/views/templates/home.jade*:

```jade
#content 
    h1 My bookmarks 
    form#create-bookmark
        input.title-field(placeholder="title")
        input.url-field(placeholder="url")
        button.btn.create-button create
    div#bookmark-list
```

Then add a listener to app view that create a send a create request to backend and add the result to the current bookmark list. Add the following line to the top of *client/app/views/app_view.coffee*

```coffeescript
    # Add the new required module: Bookmark
    Bookmark = require '../models/bookmark_model'
```

Add the following lines to *client/app/views/app_view.coffee*

```coffeescript
    # Register listener
    events:
        'click .create-button': 'onCreateClicked'

    # Handler for "click" event on the '.create-button'
    onCreateClicked: =>
        # Grab field data
        title = $('.title-field').val()
        url = $('.url-field').val()

        # Validate that data are ok.
        if title?.length > 0 and url?.length > 0

            # Data to be used to create the new model
            bookmark =
                  title: title
                  url: url

            # Save it through collection, this will automatically add it to the
            # current list when request finishes.
            @bookmarksView.collection.create bookmark,
                success: ->
                    alert "Bookmark added."
                    $('.title-field').val ''
                    $('.url-field').val ''
                error: -> alert "Server error occured, Bookmark was not saved"
        else
          alert 'Both fields are required'
```

NB: Field validation and error displaying are not clean. There are validation libraries that can help you to write it correctly and nicely display the feedback to the user. To keep code simple we didn't do it in this tutorial.
Also, Backbone has a mechanism to validate models, please see [[Backbone documentation to have more details about it|http://backbonejs.org/#Model-validate]] when you are used to Backbone enough! (advanced topic)

### Back-end

Add a new route to *config/routes.coffee*. To save the model BackboneJS send a POST request to the back-end.

```coffeescript
    map.post 'bookmarks', 'bookmarks#create'
```

Then add corresponding action to *app/controllers/bookmarks_controller.coffee*.

```coffeescript
action 'create', ->
    Bookmark.create req.body, (err, bookmark) =>
        if err
            send error: true, msg: "Server error while creating bookmark.", 500
        else
            send bookmark, 200
```


## Delete a bookmark

### Front-end

To allow bookmark deletion you have to add a delete button to the bookmark template, *client/app/views/templates/bookmark.jade*

```jade
.title #{model.title}
.url 
    a(href="#{model.url}") #{model.url}
button.delete-button delete
```
Then in the view, we register the delete button click event and link it to a function that deletes
the model. The view is removed from the DOM in the BookmarsView thanks to the "remove" event handler. Add the following to *client/app/views/bookmark_view.coffee*

```coffeescript
    # Register event
    events:
        'click .delete-button': 'onDeleteClicked'

    onDeleteClicked: ->
        @$('.delete-button').html "deleting..."
        @model.destroy
          error: ->
                alert "Server error occured, bookmark was not deleted."
                @$('.delete-button').html "delete"
```
When you click on delete button you see that it sends a DELETE request to backend on a route composed
of bookmarks path and model ID.

### Back-end

So let's add this route to our backend. File *config/routes.coffee*:

```coffeescript
    #:id means that this part of the route should be considered 
    # as a variable called ID.
    map.del 'bookmarks/:id', 'bookmarks#destroy'
```

Then add the corresponding action, to controller. File *app/controllers/bookmarks_controller.coffee*:

```coffeescript
action 'destroy', ->
    @bookmark.destroy (err) ->
        if err
            compound.logger.write err
            send error: 'Cannot destroy bookmark', 500
        else
            send success: 'Bookmark succesfuly deleted', 200
```

With, this time a little particularity, we wrote a pre-function that ensure that bookmark really exists and load it before we use it.  File *app/controllers/bookmarks_controller.coffee*:

```coffeescript
before ->
    # Find bookmark
    Bookmark.find req.params.id, (err, bookmark) =>
        if err or not bookmark
            send error: true, msg: "Bookmark not found", 404
        else
            @bookmark = bookmark
            next()
# Make this pre-treatment only before destroy action.
, only: ['destroy']
```

# Going further using our utility classes
You could be done there but there is one more thing we want you to do. Do you remember that big BookmarksView class with sub views management. You probably will have other views that will have to deal with sub views so writing the same code again and again can be tedious. We are programers, we are lazy. Instead of extending BaseView, we are going to extend ViewCollection. Rewrite *client/app/views/bookmarks_view.coffee*:
```coffeescript
# This is where we import required modules
ViewCollection = require '../lib/view_collection'
BookmarkView  = require './bookmark_view'

module.exports = class BookmarksView extends ViewCollection

    # This is the template we wrote above
    template: require('./templates/home')

    # This is the class that will be used to create view needed to render models
    itemview: BookmarkView

    # Use a CSS selector to connect your view to a DOM element already rendered.
    el: 'body.application'

    # DOM selector to connect the already rendered DOM element where you want to
    # display the subviews. Not mandatory, default is 'el'
    collectionEl: '#bookmark-list'

    # Register event
    events:
        'click .create-button': 'onCreateClicked'

    # After DOM elements have been created
    afterRender: ->

        # Must be called first
        super()

        # Show loading indicator.
        @$collectionEl.html '<em>loading...</em>'

        # Retrieves the data from the database
        @collection.fetch
            success: (collection, response, option) =>
                @$collectionEl.find('em').remove()
            error: =>
                msg = "Bookmarks couldn't be retrieved due to a server error."
                @$collectionEl.find('em').html msg


     onCreateClicked: =>
          # Grab field data
          title = $('.title-field').val()
          url = $('.url-field').val()

          # Validate that data are ok.
          if title?.length > 0 and url?.length > 0

            bookmark =
                    title: title
                    url: url
            # Save it through collection, this will automatically add it to the
            # current list when request finishes.
            @collection.create bookmark,
                success: ->
                    alert "Bookmark added"
                    $('.title-field').val ''
                    $('.url-field').val ''
                error: -> alert "Server error occured, Bookmark was not saved"
          else
              alert 'Both fields are required'
```
We strongly encourage you to check out the BaseView (*client/app/lib/base_view.coffee*) and the ViewCollection (*client/app/lib/view_collection.coffee*) to understand the magic behind it (it's not so magic though). Their usage is not mandatory yet recommended for the most simple cases. However, if you plan to do a big application (>10 views), you should consider using other Backbone's tools library like [[Marionette|https://github.com/marionettejs/backbone.marionette]].

***

Hey you know what ? You're really done this time ! You wrote your first cozy app. This one will help you to manage your bookmarks without anyone tracking your interests. Isn't life beautiful ?

All the sources of this tutorial can be found [here] (https://github.com/mycozycloud/cozy-tutorial) ;)

## Tests

Note that, we didn't cover the test aspect in this tutorial. The purpose is to not overload it with too much concepts. But keep in mind that if you need to build a robust web application, tests are mandatory.
If you think that it requires a tutorial too, feel free to contact us and we'll write one dedicated to tests.