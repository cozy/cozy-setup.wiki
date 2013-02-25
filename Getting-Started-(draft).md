## Your first application

### 0. Get the required tools

Read the "[[Setup a development environment|Setup Cozy Cloud Development environment]]" section before starting development. In a few words, developing a Cozy application requires CouchDB, Cozy Data System, Git, NodeJS, Coffeescript, Stylus and Brunch.

Start by opening the following documentation in your browser:
* [[NodeJS|http://nodejs.org/api/]]
* [[CoffeeScript|http://coffeescript.org/]]
* [[Stylus|http://learnboost.github.com/stylus/]]
* [[Jade|http://jade-lang.com/]]

We have created a CLI tool to ease your life when developing applications for CozyCloud: the [[https://github.com/mycozycloud/cozy-manager/|Cozy Manager]] ([[documentation|hhttps://github.com/mycozycloud/cozy-manager/wiki]]). To install it, just run the following command:

```
npm install cozy -g
```

NB : If you use Vagrant (see [Setup a development environment|Setup Cozy Cloud Development environment]] for more information), don’t forget to start the virtual machine.

```
cd cozy-applications/
cozy dev:start
cozy dev:vm-status
```

### 1. Get the template

You can use the Cozy manager to set up a new project:
	cozy new my-new-awesome-project --github yourgithubname

This command will create the project skeleton and install the dependencies on your local system and create the associated git repository on github. Yes, you need a github account if you want to deploy it in a CozyCloud.

### 2. Prepare your development environment

Open two terminals:
* The first one will run the server:
cd my-new-awesome-project && coffee server.coffee
* The second one will run brunch:
cd my-new-awesome-project/client && brunch w
Client side requires a compilation after each modification. This painful operation can be executed automatically after each modification thanks to Brunch.

### 3. Hack it !

That's all. Now you are ready to do your first modifications and make some new great web applications ! Read our [[tutorial|https://github.com/mycozycloud/cozy-setup/wiki/Tutorial-:-the-bookmark-application]] for a better understanding the development of your first application.

Database is already configured. To take advantage of Cozy Data system write your schema in the file db/schema.coffee then refer to the [[Cozy Adapter README|https://github.com/mycozycloud/jugglingdb-cozy-adapter/blob/master/README.md]].

#### Customize

Change *client/app/assets/icons/main_icon.png* and *client/app/assets/favicon.ico* to customize the icons of your app.

## Deploy

Make your app available through a public github repository and use the Cozy Home Application Manager to deploy your app and see the result.

If you want to test your app in a real production environment, we suggest you to build a vm with Vagrant and install the full Cozy stack on it. Then use the cozy manager to install/uninstall/update apps from the command line.

    # Setup
    sudo npm install cozy

    # Run
    cozy install myapp https://github.com/myself/myapp.git --url https://mycozy/ --password allsecret
    cozy update myapp https://github.com/myself/myapp.git --url https://mycozy/ --password allsecret
    cozy uninstall myapp --url https://mycozy/ --password allsecret 

## Test

You should write tests before coding. Notably for the backend part. As test framework, we recommend [[Mocha|http://visionmedia.github.com/mocha/]]. Look at existing code for examples !