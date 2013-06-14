Application manifest is declared in package.json.

It is composed by some fields :

   * **name**: application name
   * **description**: application description
   * **version**: application version
   * **engines**: engines used by application
   * **main**: script to start application
   * **dependencies**: application dependencies. For each dependency, it is possible to specify version.
   * **devDependencies**: application dependencies in development environment
   * **scripts**: declare scripts. As an example, script to test application
   * **permissions**: docTypes used by application

As an example:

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
      "permissions": {
             "Tree": {
                    "description": "My application needs to use Tree because ..."
                   },
            "Note": {
                   "description": "My application needs to use Note because ..."
                   }
           }
     }

Some other examples :
   * [Notes](https://github.com/mycozycloud/cozy-notes/blob/master/package.json)
   * [Todos](https://github.com/mycozycloud/cozy-todos/blob/master/package.json)
   * [Photos](https://github.com/mycozycloud/cozy-photos/blob/master/package.json)
   * [Agenda](https://github.com/mycozycloud/cozy-agenda/blob/master/package.json)