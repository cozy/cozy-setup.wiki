The last step before publishing your application is to write your application manifest.

The application manifest is where you want to declare what doctypes your application will use and why. Those information will be used by Cozy during the installation process where the user is asked whether he accepts or not to install your application.

What we call "the manifest" is actually the package.json file. This file is primarily used by [NPM](https://npmjs.org) to manage your application dependencies.
You can check out all the [possible fields for NPM](https://npmjs.org/doc/json.html). For a better readability, we advise you to use [the Nodejitsu cheatsheet](http://package.json.nodejitsu.com/).

The custom cozy fields are prefixed by "cozy-" so you can't mix them with the NPM ones. Here is the list of the custom parameters:
   * **permissions**: list of docTypes used by application. For each doctype, there is a "description" field you **should** fill to explain the user why you need this doctype.

The example is self-explanatory:

     {
        "name": "myApp",
        "description": "My application allows to ...",
        "version": "0.8.0",
        "engines": [
             "node >= 0.6.0"
        ],
        "main": "server.coffee",
        "dependencies": {
             "jugglingdb-cozy-adapter": "= 0.3.2",
             "coffee-script": "= 1.4.0",
             "cozy-realtime-adapter": "= 0.0.8"
             },
        "devDependencies": {
             "should": "= 1.2.0",
             "mocha": "= 1.6.0"
            },
       "scripts": {
             "test": "cake test"
            },
      "cozy-permissions": {
             "Tree": {
                    "description": "My application needs to use Tree because ..."
                   },
            "Note": {
                   "description": "My application needs to use Note because ..."
                   }
           }
     }

If you want to access all the doctypes (you should **never** do that anyway), simply use "All" as the doctype name.

More examples with our official applications:
   * [Notes](https://github.com/mycozycloud/cozy-notes/blob/master/package.json)
   * [Todos](https://github.com/mycozycloud/cozy-todos/blob/master/package.json)
   * [Photos](https://github.com/mycozycloud/cozy-photos/blob/master/package.json)
   * [Agenda](https://github.com/mycozycloud/cozy-agenda/blob/master/package.json)